# 01 — ARCHITECTURE TECHNIQUE « TALENTIOUS » — V2

> **Statut** : PROPOSITION soumise à validation du fondateur (2026-10-19). Ce document
> **étend** `01_ARCHITECTURE_TECHNIQUE.md` (V1, en production, inchangée) à partir de la
> **Bible V2** (`00_BIBLE_PROJET_V2.md`, validée). Il déduit l'architecture des besoins V2 ;
> il ne remplace pas l'archi V1 mais décrit les **ajouts** et les **corrections**.
> Issu du council Archi (solution, cloud/devops, data, sécurité, finops) — positions
> réconciliées ci-dessous. Après validation → `/contrats` puis `/roadmap`.

---

## 0. Ce que la V2 change (vue d'ensemble)

La V2 porte sur **la forme** du document et l'élargissement fonctionnel. Trois chantiers socle
débloquent tout le reste (séquencement Bible §3.3) :

1. **Service d'export dédié** (rendu PDF serveur déterministe + .docx) — 6ᵉ service Cloud Run.
2. **Package de rendu partagé** (`@talentious/cv-render`) — un seul arbre React consommé par
   l'aperçu écran **et** le service d'export (garantit « aperçu = PDF »).
3. **Thème CV découplé** des tokens globaux de l'app + **registre de templates** (`template_id`).

Puis les capacités : lettre de motivation, score ATS, variantes/bibliothèque, multilingue
FR+EN, relecture IA, export .docx.

### Topologie cible

```
Navigateur
   │ HTTPS
   ▼
Firebase Hosting (CDN) ──► Frontend Next.js ──(importe)──► @talentious/cv-render (package partagé)
   │                                                              ▲
   ▼ REST (Bearer + refresh)                                      │ (importe le même package)
Backend FastAPI (Cloud Run, max 1 instance — orchestrateur)       │
   │  ├── Cloud SQL PostgreSQL (JSONB)                            │
   │  ├── httpx + OIDC IAM ──► analyseur-offre   (privé)          │
   │  ├── httpx + OIDC IAM ──► redacteur-cv      (privé)  ← + endpoints /generate-letter, /review
   │  ├── httpx + OIDC IAM ──► parser-pdf        (privé, import)  │
   │  └── httpx + OIDC IAM ──► EXPORT-SERVICE    (privé, NOUVEAU) ┘  Node + Playwright (Chromium épinglé)
   │                              │  rend le package partagé via setContent (payload injecté)
   │                              │  egress VERROUILLÉ, JS désactivé, polices embarquées
   │                              ▼
   │                           PDF / .docx  ──► GCS (europe-west9)
   ▼
Score ATS : calcul DÉTERMINISTE au backend (zéro LLM pour le teaser gratuit)
```

---

## 1. Service d'export (rendu PDF serveur + .docx) — chantier socle n°1

**Décision** : un **6ᵉ service Cloud Run dédié `export-service`**, privé, sur le modèle des agents.

| Paramètre | Valeur | Justification |
|---|---|---|
| Runtime | Node 20 + Playwright (Chromium **épinglé** = version Playwright figée) | Déterminisme ; même moteur que l'aperçu |
| Image | `mcr.microsoft.com/playwright` (version épinglée), multi-stage, non-root (`pwuser`), **polices embarquées** | Fiabilité (deps système incluses) + résidence UE (pas de Google Fonts) |
| Région | `europe-west9` | Résidence UE (données perso rendues ici) |
| Dimensionnement | 2 vCPU, 2 Gi, `cpu_idle=true`, `startup_cpu_boost=true` | 1 Gi trop juste pour A4 + polices |
| Scaling | **min=0**, max=2, concurrency=1 | Coût borné (scale-to-zero), 1 rendu/instance |
| Timeout | 120 s (garde-fou ; rendu normal 3-8 s) | |
| IAM | SA dédié **sans aucun rôle projet** ; `run.invoker` = backend-SA uniquement | Moindre privilège, anti-SSRF |
| Réseau | **egress verrouillé** (allowlist vide ; blocage `169.254.169.254` + RFC1918) | Anti-SSRF / anti-exfiltration / UE |

**Pattern de rendu retenu — Option B (autonome, payload injecté)** :
1. Backend vérifie l'autorisation (ownership + droit premium), puis POST au service d'export
   le payload **résolu** `{cv_content, template_id, theme_cv, lang}` via OIDC (`iam_auth.auth_headers`).
2. Le service rend le **package partagé** en `setContent(html_généré_serveur)` — **aucun `page.goto`
   vers une URL, aucun appel API ni session pendant le rendu**.
3. Attente `document.fonts.ready && window.__CV_READY__`, `emulateMedia('print')`, viewport/DPR fixes.
4. `page.pdf()` → octets → backend → **GCS** (`gcs_pdf_url` / `gcs_docx_url`, déjà modélisé) →
   download **proxifié** par le backend.

> **Rejeté** : (A) naviguer vers la route print du frontend — ajoute une surface SSRF, un jeton
> dans les access logs, une dépendance réseau non déterministe ; (C) WeasyPrint/Python — ne
> reproduit pas Tailwind/flex ni l'auto-fit → casse le WYSIWYG ; (D) Playwright dans le backend
> mono-instance — rayon de souffle maximal, contention avec l'orchestration.

**Cold start** ~4-8 s, **masqué par l'enveloppe async** (job + polling, déjà en place depuis la V1,
imposée aussi par la coupure CDN 60 s). `min=1` (~15-40 €/mois) **seulement si** la latence p95 gêne
la conversion une fois les paiements ouverts.

**.docx** : généré **par le service d'export** depuis le **contenu structuré** (lib `docx`), mise en
forme **simplifiée assumée** (D8), **jamais depuis le PDF**. Stocké en GCS, re-téléchargeable
gratuitement (D1). *(Alternative `python-docx` au backend viable mais réintroduit de la charge sur
l'instance unique — écartée au profit de la séparation.)*

---

## 2. Package de rendu partagé & multi-template/thème — chantier socle n°2 et n°3

- **`@talentious/cv-render`** : `CVRenderer` + templates + logique de thème extraits en package
  importé par Next (aperçu) **et** le service d'export (PDF/docx). **Seul moyen de garantir
  l'invariant Bible « aperçu = PDF ».** Toute route print divergente ou renderer dupliqué casse
  l'invariant.
- **Registre de templates** : map `template_id → TemplateComponent(cv_content, theme, lang)`.
  Table de référence **`cv_templates`** (`template_id`, `name`, `sector`, `persona`, `is_free`) →
  gating **data-driven** (le gratuit = `modern_sobre`, D2), pas codé en dur. Fallback `modern_sobre`.
- **Thème CV = données** injectées en **CSS custom properties CV-scopées** (`--cv-accent`,
  `--cv-text`, `--cv-font-heading`…). **Correction impérative** : `CVRenderer.tsx` lit aujourd'hui
  les tokens **globaux de l'app** (`text-action`, `bg-action/10`, `marker:text-action` = le vert
  `#38A169`, lignes ~56/115/146/163/302) → **viole directement** « Thème CV découplé » (Bible §1.4,
  §5.2, D2). Les templates ne liront QUE des tokens CV-scopés.
- **Polices** : jeu **curaté et embarqué** (pas de choix libre) → déterminisme + accessibilité +
  anti « gabarit Canva ».
- **Garde accessibilité** : validation **contraste serveur** avant sauvegarde d'un thème custom
  (un Thème utilisateur ne doit pas produire un contraste illisible — Bible §6.4).
- **Frontière fond/forme sanctuarisée** : le CV Généré = contenu pur (aucune forme) ; la forme =
  `template_id + theme_cv + lang` sur la Variante. **Les agents n'ont jamais connaissance des
  templates/thèmes.**

---

## 3. Capacités IA — pas de prolifération d'agents

| Capacité | Décision | Pourquoi |
|---|---|---|
| **Score ATS (teaser gratuit)** | **Calcul DÉTERMINISTE au backend** : recouvrement entre les `hard_skills/soft_skills/key_responsibilities` de l'**Analyse d'offre** (réutilise `analyseur-offre` tel quel) et le contenu CV. **Zéro appel LLM.** | **Reproductible** (exigence Bible) + **coût ~nul** (neutralise le risque n°1 FinOps : le gratuit à l'échelle SEO/bots) |
| **Détail ATS + correctifs (premium)** | Peut appeler Vertex pour la reformulation, **jamais pour le score lui-même** | Coût payé par le premium |
| **Lettre de motivation** | **Endpoint `/generate-letter`** sur `redacteur-cv` (après résorption de la dette #6 — `prompt_loader`/`vertex_ai_service` dupliqués). Réutilise l'Analyse d'offre (cohérence Pack). Async job. | Évite de tripler le boilerplate pour un solo |
| **Relecture IA** | **Endpoint `/review`** sur `redacteur-cv`. Contenu seul, suggestions accept/refus, **ne modifie jamais sans validation**. Plafonnée (≈20-30/jour/Pass, D9). Async job. | Coût borné, patron §5.2 |
| **Multilingue FR+EN** | **Paramètre `target_language`** sur writer/lettre (**re-rédaction en visant l'offre EN**, pas traduction littérale — D7) + **i18n dans le renderer** (mois et titres de sections aujourd'hui codés FR en dur dans `CVRenderer.tsx`) | Pas un agent |

**Jobs généralisés** : `cv_jobs` + colonne **`job_type`** (`cv_generation|letter_generation|export|review` — noms du CONTRAT, R2 soldé à M1-T06 : un seul type `export`, PDF vs docx est un paramètre du job)
et **assouplir l'unicité** « 1 job actif/user » → **« 1 actif par (user, job_type) »** (sinon un
Pack CV+lettre ne peut pas se générer). L'exécution async **reste in-process (BackgroundTasks) pour
la V2** — voir §6 (tension async) et ADR-JOBS.

---

## 4. Modèle de données (PostgreSQL + JSONB + Alembic — pas de NoSQL)

On reste sur le mix relationnel + JSONB (relations fortes Offre↔Variante↔Lettre↔Score + contraintes
d'intégrité + FK comptables ; contenu semi-structuré en JSONB colonne). **Invariant** : `cv_data_json`
reste **contenu pur** ; la forme vit dans des colonnes/FK **sœurs**.

- **`generated_cvs` DEVIENT la Variante de CV** (garder le nom physique pour ne pas casser
  `cv_jobs.cv_id` ni la prod). Ajouts : `theme_json JSONB` (**snapshot** du thème appliqué),
  `theme_preset_id FK→cv_themes` (nullable), `language ENUM(fr,en)`, `offer_id FK→job_offers`
  (nullable), `created_under_pass BOOL`, `gcs_docx_url`, `parent_variant_id` self-FK (lignée des
  duplications). **Pas de table « famille »** : la Bibliothèque = `WHERE user_id = ?`.
- **Thème en snapshot, pas FK mutable** : une FK partagée mutable ferait qu'éditer un thème muterait
  **tous** les documents qui le référencent → viole « propre au CV » **et** D1. Le snapshot
  `theme_json` fige le thème sur le document (D1-safe par construction). `cv_themes` = presets
  système seedés immuables (anthracite gratuit `is_free=true` + presets premium).
- **`cover_letters`** : `cv_variant_id`, `offer_id`, `content_json JSONB` (contenu pur), `language`,
  `created_under_pass`, urls export. **Ne duplique PAS template/thème** — les **dérive** du CV
  (« même Template, même Thème par construction » = le Pack §3.4).
- **`ats_scores`** : `cv_variant_id`, `offer_id`, `score SMALLINT` (gratuit visible),
  `missing_keywords JSONB` + `detail_json JSONB` (premium, **lazy-compute** nullable), unique
  `(cv_variant_id, offer_id)`.
- **`job_offers`** : `user_id`, `raw_text`, `analysis_json JSONB`. **Cache par hash du texte**
  (une même annonce partagée = gratuite après le 1er appel) → levier coût FinOps.
- **`invoices` (découplée, append-only, schéma `billing` séparé)** : `user_id FK ON DELETE SET NULL`,
  `career_pass_id FK ON DELETE SET NULL`, `invoice_number` séquentiel immuable, snapshot dénormalisé
  (`buyer_*`, `amount_cents`, `vat_mention`…), `pdf_url`. **Résout L5 (10 ans) vs Art.17** : l'effacement
  RGPD met `user_id` à NULL mais conserve la facture auto-portante (base légale : obligation comptable,
  Art.17(3)(b)). La routine de suppression de compte doit **SET NULL (jamais DELETE)** sur `invoices`.

**D1 (anti-ressentiment) = aucune écriture à l'expiration** : l'état « verrouillé » est **calculé à
l'exécution** (`career_passes.valid_until` + `created_under_pass`), jamais persisté. Édition possible
ssi `Pass actif OU document full free-tier`. **Re-téléchargement toujours autorisé** (lecture GCS).

**Migrations Alembic** (head actuel `a6e7f8a9b0c1`), **additives/réversibles**, ordre imposé par les
FK : `job_offers` → `cv_templates` (+ **backfill des `template_id` existants avant la FK**) →
`cv_themes` → ALTER `generated_cvs` (+ backfill `theme_json`=anthracite, `language`='fr',
`created_under_pass`=false ; `cv_data_json` **non transformé**) → `cover_letters` → `ats_scores` →
`invoices`. **Rétro-compat CV V1 garantie.** Enums : pattern `values_callable` (minuscules) déjà en place.

---

## 5. Sécurité (threat model des nouvelles surfaces)

**Posture V1 à préserver (ne pas régresser)** : anti-injection de prompt éprouvée (neutralisation des
clôtures + `.replace` jamais `.format` + coercition post-LLM liste blanche), OIDC service-to-service,
gating serveur (`check_career_pass_or_admin`), webhook Stripe idempotent source de vérité.

**BLOQUANT (conditionne la livraison du socle)** :
- **Service d'export** : egress verrouillé (anti-SSRF / metadata GCP `169.254.169.254` / RFC1918) ;
  **entrée = `setContent` d'un HTML serveur assaini**, jamais une URL ni le HTML brut du front ;
  **JavaScript désactivé** dans le rendu (un CV est statique → tue l'XSS/exfiltration) ; service
  **privé OIDC**, SA sans rôle ; **sandbox Chromium conservé** — `--no-sandbox` seulement en dernier
  recours **avec compensations** (non-root, FS read-only, seccomp, **contexte par requête tué**,
  egress verrouillé, JS off) → **ADR**.
- **Contenu utilisateur rendu** : **autoescape ON** au template (Jinja/JSX échappé) ; **aucun HTML
  utilisateur interprété** (`dangerouslySetInnerHTML` interdit sur contenu user ; markdown restreint
  + sanitisation allowlist si mise en forme minimale).
- **Faille latente V1 à corriger** : la sortie du rédacteur est stockée **brute** (`cv_worker.py:100`,
  `cv_data_json=cv_data`, sans coercition) — inoffensive tant qu'on la réaffiche, **dangereuse une fois
  rendue en HTML serveur** → **coercer la sortie writer en liste blanche** (comme l'import) avant
  stockage/rendu.
- **Nouveaux flux IA** : l'offre collée **et** le CV existant (relecture) = entrées non fiables →
  répliquer le patron fence + coercition. **Gating serveur systématique** : chaque capacité premium
  vérifiée côté serveur ; quota variantes = `COUNT` en DB ; **download = ownership (pas de Pass),
  génération/édition = Pass** (D1) ; anti-IDOR (`user_id`) sur Variante/Lettre/Score/Pack.
- **Résidence UE** : service d'export + nouveaux appels IA en `europe-west9`/`eu` ; pas de log de
  contenu CV vers un sink hors UE.

**IMPORTANT (avant montée en charge / encaissement)** : CSP restrictive sur le document ;
**rate-limit partagé** (le rate-limit in-memory devient faux dès `max_instances>1` — cf. §6) ;
validation stricte du Thème (couleurs regex/allowlist, polices allowlist embarquée) ; CSV/formula
injection sur `.docx` (préfixer `= + - @`) ; `.docx` OOXML pur sans macro ; cloisonnement
facture/effacement (G3/§4) ; avertissement « score = indicateur, non garantie » (D10, UI + CGV).

---

## 6. Infra, CI/CD, coût & la tension « backend mono-instance »

**Terraform** (sur le modèle agents) : `google_service_account.export` (sans rôle) ;
`google_cloud_run_v2_service.export_service` (2 vCPU/2 Gi, min0/max2, concurrency1, timeout 120s,
`cpu_idle=true`, `execution_environment=gen2`, `ignore_changes[image]`) ; `run.invoker` = backend-SA ;
env backend `EXPORT_SERVICE_URL`. **Budget enfin dans Terraform** (`google_billing_budget`, dette V1
§8.3) : ~50 €/mois, seuils 50/80/100/120 % + **budget filtré Vertex AI** (~15 €) + **alerte de rythme**
(métrique de logs « appels LLM/jour », détecteur rapide car les budgets GCP ont des heures de latence).

**CI/CD** (`deploy-prod.yml`) : ajouter `export-service` à la matrice build + boucle deploy + filtre
`paths` ; vérifier que `github-deployer` a `iam.serviceAccountUser` sur le nouveau SA ; **amorçage en
2 temps** (pousser une image `:latest` avant le 1er `apply`) ; smoke test via ID token (service privé) ;
**ordre** : export-service + frontend (package) **avant** le backend qui les appelle (ou repli propre
côté backend) — cohérent avec la leçon V1 « images déployées avant `terraform apply` qui change le
service ». Image Chromium lourde → **Dependabot/Renovate + scan Trivy (fail CRITICAL) + rebuild mensuel**
+ rétention Artifact Registry.

**Coût projeté (ordres de grandeur, à revalider sur la grille Vertex réelle)** :
- Socle V1 actuel ≈ **15-25 €/mois** (Cloud SQL f1-micro domine).
- V2 au repos / bêta ≈ **20-45 €/mois** (export-service min=0 ≈ 0-2 €).
- Le **vrai risque = Vertex**, piloté par le **score ATS gratuit** à l'échelle (jusqu'à plusieurs
  centaines d'€/mois sans garde-fous). → **neutralisé** par le **score déterministe sans LLM** (§3) +
  cache par hash (analyse d'offre) + plafonds (D3/D9) + **kill-switch applicatif** (plafond IA
  journalier : passage en mode dégradé/file, pas d'erreur 500 — car les alertes budget GCP ne coupent rien).

**Tension n°1 — backend mono-instance** : le rate-limit in-memory + l'unicité de job présupposent
**1 instance**. La V2 ajoute de l'orchestration (export, lettre, relecture, détail ATS) sur cette seule
instance. **Décision V2** : le gros du calcul étant **déporté** sur l'export-service, l'instance reste
légère → on **garde BackgroundTasks + max=1 pour la V2 bêta**. **ADR-JOBS écrit le déclencheur** :
avant tout passage `max_instances>1` (ou besoin de durabilité des jobs), migrer vers **Cloud Tasks**
(file durable) **et** remplacer le rate-limit par un **store partagé (Memorystore/Redis)**. Ce n'est
pas de la dette cachée : la frontière et son chemin de sortie sont actés.

---

## 7. ADR à acter (synthèse — détail en `docs/adr/` lors de l'implémentation)

| # | ADR | Décision | Alternatives rejetées |
|---|---|---|---|
| 1 | **ADR-PDF-RENDER** (priorité) | Service `export-service` dédié Node+Playwright privé, déterministe (Chromium épinglé, polices embarquées), **payload injecté sans appel API** (Option B), OIDC, async, GCS | WeasyPrint (pas de WYSIWYG) ; Playwright dans le backend ; `window.print()` ; navigation vers la route print |
| 2 | **ADR-RENDER-PACKAGE** | Package `@talentious/cv-render` partagé Next + export-service | Renderer dupliqué ; rendu serveur distinct de l'aperçu |
| 3 | **ADR-THEME-DECOUPLED** | Thème CV en données via CSS custom properties CV-scopées ; polices curatées embarquées ; corriger l'usage des tokens globaux | Héritage des tokens Tailwind de l'app (état actuel, viole la Bible) ; polices libres |
| 4 | **ADR-TEMPLATE-REGISTRY** | Registry `template_id→composant` + `cv_templates(is_free)` ; gratuit = `modern_sobre` | Template dans le contenu ; forks d'éditeur par template |
| 5 | **ADR-ATS-DETERMINISTIC** | Score ATS calculé au backend, reproductible, **zéro LLM** pour le teaser ; LLM = correctifs premium | Scoring LLM (non reproductible, coût) ; agent de scoring |
| 6 | **ADR-GENERATIVE-ENDPOINTS** | Lettre + relecture = endpoints sur `redacteur-cv` (après dédup) ; `target_language` en paramètre | Un agent par capacité ; traduction littérale pour l'EN |
| 7 | **ADR-DOCX-FROM-CONTENT** | `.docx` depuis le contenu structuré (simplifié, D8) sur l'export-service | PDF→docx ; LibreOffice headless |
| 8 | **ADR-JOBS** | `job_type` + unicité par (user, type) ; async in-process pour V2 **+ déclencheur écrit** → Cloud Tasks + Memorystore avant scale | BackgroundTasks sans issue ; monter max_instances sans store partagé |
| 9 | **ADR-CONTENT-SCHEMA** | Schéma de contenu CV **canonique unique** (writer-output == renderer-input) + coercition de la sortie writer | Transformation runtime (déjà combattue en V1) ; stockage LLM brut |
| 10 | **ADR-INVOICES** | Table `invoices` découplée (schéma `billing`, `ON DELETE SET NULL`, snapshot dénormalisé) | Facturation en cascade utilisateur (viole L5) |
| 11 | **ADR-RENDER-SECURITY** | Durcissement headless : JS off, egress verrouillé, `setContent` assaini, sandbox (ou `--no-sandbox` + compensations), CSP | `page.goto` user URL ; HTML utilisateur interprété |
| 12 | **ADR-GATING** | Gating serveur systématique ; download=ownership, génération/édition=Pass (D1) ; quota par COUNT ; anti-IDOR | Confiance au frontend ; Pass requis au download (casse D1) |

---

## 8. Risques & décisions à remonter au fondateur

**Arbitrages que j'ai tranchés (modifiables)** :
- **Option B de rendu** (package partagé) : plus robuste/déterministe/sûr, **mais** coût d'extraction
  du package en amont (effort V2 supplémentaire). C'est le prix de l'invariant « aperçu = PDF ».
- **`export-service` min=0** : ~0 € au repos mais cold start ~4-8 s (masqué par l'async). `min=1`
  coûterait 15-40 €/mois — reporté après ouverture des paiements si la latence gêne.
- **Async in-process conservé pour la V2** (Cloud Tasks + Memorystore **différés** avec déclencheur
  écrit) : évite coût/complexité en bêta ; la frontière est explicite, pas cachée.
- **`.docx` sur l'export-service** (pas au backend) : sépare la charge de l'instance unique.

**Risques principaux** :
1. Déterminisme fragile (polices tardives, auto-fit mesurant `scrollHeight`) → `fonts.ready` +
   `__CV_READY__` obligatoires + test de non-régression visuelle sur CV de référence.
2. Coût Vertex non borné si le score gratuit repassait par un LLM → **le score déterministe est non
   négociable**.
3. Maintenance Chromium (CVE mensuelles) = charge réelle pour un solo (le vrai coût, plus que l'€).
4. Incohérence du modèle de contenu (writer-output vs renderer-input) à unifier **avant** d'empiler
   les templates (ADR-9).
5. `--no-sandbox` si le sandbox Cloud Run s'avère incompatible → acceptable **uniquement** avec la pile
   de compensations + JS off (ADR-11).

**Dépendances décisions ouvertes Bible §7.1** : D3 (volume score gratuit) conforte le score
déterministe ; D7 (EN = re-rédaction) ; D9 (plafond relecture). Non bloquantes pour le socle.

---

## 9. Statut

**Prêt pour `/contrats`** (puis `/roadmap`) sur les 3 chantiers socle, **sous réserve de validation
du fondateur** sur ce document et sur les arbitrages §8. Les 12 ADR seront rédigés individuellement
dans `docs/adr/` au fil de l'implémentation.
