# 00 — BIBLE DU PROJET « TALENTIOUS » — V2

> **Statut** : **VALIDÉE par le fondateur le 2026-10-19** (D1, D2, D6 tranchées — cf. §7.0). Ce document
> **étend** `00_BIBLE_PROJET.md` (V1, inchangée). Après validation, les deux seront fusionnés.
> Il fixe le **quoi** et le **pourquoi** ; le **comment** technique relève de `/archi`.
> Toutes les décisions stratégiques ci-dessous sont **déjà validées** par le fondateur.
> Les points non tranchés sont isolés en section 7.

---

## 1. Vision & problème (V2)

### 1.1 Où en est la V1

La V1 est **en production** (talentious.app, GCP `europe-west9`, données et traitements IA
confinés à l'UE). Sa valeur est sur le **fond** : à partir d'un Profil Maître et d'une Offre,
elle produit un CV dont le contenu est réécrit et aligné sur l'offre. Ce fond est de bonne
qualité et **n'est pas remis en cause** par la V2.

### 1.2 Problème que la V2 adresse

Un CV bien rédigé ne suffit pas à convaincre. Aujourd'hui :

- **La forme est unique** : un seul rendu, une seule couleur, identique pour un étudiant,
  un cadre ou un freelance. Il ne se distingue pas, et ne s'adapte pas au secteur visé.
- **Le candidat ne sait pas si son CV colle à l'offre** : il n'a aucun indicateur objectif
  ni liste des mots-clés manquants.
- **Une candidature, c'est plus qu'un CV** : la lettre de motivation reste à écrire ailleurs.
- **Le travail se disperse** : un CV par offre, sans bibliothèque ni versions, sans langue
  anglaise, sans format Word éditable.
- **L'export PDF est fragile** (impression navigateur), donc peu fiable pour une pièce
  aussi décisive.

### 1.3 Vision V2

> Passer d'« **un CV bien rédigé** » à « **un CV bien rédigé ET bien mis en forme, décliné
> et optimisé pour chaque candidature, avec sa lettre de motivation assortie** ».

### 1.4 Principes directeurs (invariants V2)

1. **Le fond reste roi** : la forme n'altère jamais le contenu produit par l'IA ; elle le sert.
2. **Le travail du candidat lui appartient** : un document déjà créé reste toujours
   consultable et téléchargeable (cf. §4.4).
3. **Zéro piège commercial** : pas d'abonnement, pas de reconduction tacite, prix affiché
   = prix payé.
4. **Lisibilité avant décor** : un CV doit rester lisible par un humain pressé et par un
   outil de tri automatique ; tout graphisme est au service de cette lisibilité.
5. **Souveraineté conservée** : les contraintes de résidence UE de la V1 s'appliquent à
   toutes les nouvelles capacités (lettre, relecture, score, traduction).
6. **Qualité V1 de production** : le périmètre est borné, jamais la qualité. Pas de dette
   volontaire.

### 1.5 Contraintes produit actées

- **Fondateur = développeur solo** : le périmètre est séquencé (cf. §3.3) ; chaque
  incrément livre une valeur utilisable.
- **Rendu PDF côté serveur** (contrainte produit actée, détail en `/archi`) : nécessaire
  pour des graphismes fidèles et identiques d'un appareil à l'autre. Le PDF doit être
  **déterministe** : même CV, même résultat.
- **Bêta actuellement gratuite** : la bascule vers l'encaissement réel est conditionnée
  aux prérequis légaux du §4.5.

---

## 2. Personas & cas d'usage prioritaires

Les 2 personas fonctionnels de la V1 (« candidat pressé », « candidat méticuleux ») et
l'admin restent valables : ils décrivent des **comportements**. Les 4 personas V2 ci-dessous
décrivent des **segments de marché**, chacun associé à un **secteur de Templates**.

| #   | Persona                                | Situation                                                                      | Ce qu'il valorise                                           | Willingness to pay                                       | Template-secteur                                    |
| --- | -------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------- |
| P1  | **Jeunes diplômés & étudiants**        | Premier emploi, stage, alternance ; beaucoup de candidatures, peu d'expérience | Rapidité, CV propre et crédible, gratuité                   | Faible, sensible au prix                                 | Moderne / simple                                    |
| P2  | **Demandeurs d'emploi & reconversion** | Recherche active et intense, parfois changement de métier                      | Matching avec l'offre, lettre assortie, variantes par offre | Moyenne, forte valeur perçue du matching et de la lettre | Corporate/sobre, Moderne, Tech selon le métier visé |
| P3  | **Cadres & profils expérimentés**      | Peu de candidatures mais enjeu élevé ; CV dense                                | Sobriété, crédibilité, export Word, relecture               | Élevée                                                   | Corporate/sobre, Académique                         |
| P4  | **Freelances & indépendants**          | Se présentent à des clients autant qu'à des employeurs                         | Personnalisation, identité visuelle                         | Moyenne                                                  | Créatif, Tech                                       |

> Le persona P4 s'intéresse aussi au partage par lien : **différé** (cf. §3.2).
> Le persona P1 est aussi le **moteur d'acquisition** (SEO, volume), d'où l'offre gratuite
> réelle du §4.

### 2.1 Cas d'usage prioritaires

**P1 — Camille, 22 ans, cherche une alternance en marketing**

- Importe son CV d'étudiante, colle 8 offres sur deux semaines.
- Gratuit : génère un CV (1 template, FR), voit un **Score ATS** de 54 %, télécharge un PDF propre.
- Convaincue par le score, elle prend un Pass 30 jours pour voir ce qui manque, obtenir une
  lettre pour chaque offre et décliner son CV.

**P2 — Karim, 38 ans, en reconversion vers la data**

- Cible 25 offres avec des intitulés différents.
- Pour chaque offre : une **Variante de CV**, le **détail ATS** (mots-clés manquants +
  correctifs), une **Lettre de motivation** assortie (même template, même thème).
- Prend un Pass 90 jours. Sa recherche dure 6 semaines : il n'y revient pas ensuite.

**P3 — Sophie, 45 ans, directrice commerciale**

- Veut un CV sobre et un fichier **Word** éditable à ajuster elle-même.
- Demande une **Relecture IA** avant d'envoyer, puis une **version EN** pour un poste
  à l'international.
- Revient 3 ans plus tard pour un nouveau Pass : ses anciens CV l'attendent.

**P4 — Léo, 31 ans, développeur freelance**

- Veut un CV/dossier de compétences à son image : **Thème CV** personnalisé (couleurs, polices),
  Template tech ou créatif.
- Décline une Variante par mission visée.

### 2.2 Cas d'usage secondaire conservé

- **L'admin (fondateur)** : bypass du paiement et supervision (inchangé V1). Il bénéficie
  de toutes les capacités premium.

---

## 3. Périmètre V2 de production

### 3.1 Dans le périmètre

| #   | Capacité                                | Description produit                                                                                                                                           | Statut                                |
| --- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| 1   | **Templates multiples**                 | 4 à 5 Templates, un par secteur/persona (ex. corporate/sobre, moderne, tech, académique, créatif). Le `template_id` existant est enfin utilisé.               | Évolution                             |
| 2   | **Thème CV personnalisable**            | L'utilisateur choisit couleurs et polices. **Prérequis acté** : le Thème CV est un modèle **propre au CV**, indépendant des couleurs de l'interface de l'app. | Évolution                             |
| 3   | **Mise en forme et graphismes avancés** | Colonnes, barres de niveau, icônes ; introduits **graduellement**, après la mise en place du Rendu serveur.                                                   | Évolution                             |
| 4   | **Lettre de motivation**                | Nouvelle capacité. Liée à une Offre (réutilise l'Analyse d'offre). Forme un **Pack de candidature** avec le CV : même Template, même Thème. Premium.          | Nouveau                               |
| 5   | **Score ATS / matching**                | Score du CV face à une Offre + mots-clés manquants. Le **score est gratuit** (teaser) ; le **détail et les correctifs sont premium**.                         | Nouveau                               |
| 6   | **CV multilingue FR + EN**              | Génération et rendu en français et en anglais. **Uniquement ces 2 langues** en V2.                                                                            | Nouveau                               |
| 7   | **Variantes de CV par offre**           | Bibliothèque de versions : dupliquer, adapter à une offre, retrouver, comparer. Gestion de premier rang, pas un contournement.                                | Nouveau                               |
| 8   | **Export .docx**                        | Fichier Word éditable, en plus du PDF.                                                                                                                        | Nouveau                               |
| 9   | **Relecture IA**                        | Suggestions d'amélioration sur un CV existant (le candidat accepte ou refuse).                                                                                | Nouveau                               |
| 10  | **Rendu serveur du PDF**                | Contrainte produit : PDF fiable et fidèle (cf. §1.5).                                                                                                         | Évolution                             |
| 11  | **Offre gratuite / premium + Pass**     | Application du découpage du §4 (accès conditionné au Pass).                                                                                                   | Évolution (le CareerPass existe déjà) |

### 3.2 Hors-périmètre V2 assumé (différé, à réévaluer après la V2)

| Élément différé                              | Raison                                                                                      | Qui le regrette         |
| -------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------- |
| **Partage par lien / mini-portfolio public** | Surface produit, sécurité et vie privée supplémentaires ; ne sert pas la vision V2 centrale | Surtout P4 (freelances) |
| **Suivi de candidatures (tracker)**          | Autre produit dans le produit ; pas nécessaire pour livrer un meilleur CV                   | P2                      |

Hors-périmètre implicite, non listé comme différé : toute langue autre que FR/EN, tout
abonnement récurrent, toute nouvelle capacité non listée en §3.1. **Tout ajout passe par
une décision explicite** consignée dans cette Bible (garde-fou anti-dérive).

### 3.3 Séquencement recommandé (cadrage, pas planning)

Le fondateur étant seul, l'ordre suit les dépendances **métier** (le détail relève de `/roadmap`) :

1. Rendu serveur du PDF et Thème CV découplé (**socle**, bloque 1, 2, 3, 8).
2. Templates multiples + Thème CV.
3. Score ATS, Variantes, Lettre de motivation (fort levier de conversion).
4. Multilingue, Relecture IA, export .docx.
5. Graphismes avancés (graduels, après 1).
6. Bascule vers l'encaissement réel (conditionnée au §4.5).

### 3.4 Critères de succès V2 (à qualifier en `/roadmap`)

- Un utilisateur gratuit voit son Score ATS sans friction.
- Un Pack de candidature (CV + lettre) est cohérent visuellement par construction.
- Un PDF est identique d'une génération à l'autre.
- Aucun document existant n'est perdu ni bloqué à l'expiration d'un Pass.

---

## 4. Modèle de monétisation

### 4.1 Modèle validé : **Freemium + Pass one-time** (pas d'abonnement récurrent)

**Pourquoi pas d'abonnement ?**

- La recherche d'emploi est **épisodique** : on en a besoin intensément quelques semaines,
  puis plus pendant des mois ou des années.
- L'abonnement crée du **churn**, du **ressentiment** (« j'ai oublié de résilier »), une
  **lourdeur juridique** (reconduction tacite, loi Chatel, résiliation en 3 clics) et des
  **chargebacks**. C'est disproportionné pour un fondateur solo.
- Le **Pass one-time** épouse le rythme épisodique et **re-monétise naturellement** au fil
  d'une carrière (cas Sophie).

**Confirmation par la veille marché** (légère, 4 recherches, oct. 2026 ; sources majoritairement
déclaratives, à ne pas surinterpréter) : les plaintes récurrentes visant Zety ou Resume.io
portent sur des **essais à faible prix qui basculent en abonnement** (ordre de grandeur
rapporté : 2-3 $ pour 7-14 jours, puis 24-25 $ récurrents), des prélèvements non anticipés
et une résiliation perçue comme peu claire. C'est exactement ce que Talentious s'interdit.

### 4.2 Pass (réutilise le `CareerPass` existant)

| Pass          | Durée    | Prix validé |
| ------------- | -------- | ----------- |
| Pass 30 jours | 30 jours | **~6 €**    |
| Pass 90 jours | 90 jours | **~14 €**   |

Paiement unique, **aucune reconduction**. Le prix définitif TTC affiché sera fixé au
lancement de l'encaissement (cf. 4.5, TVA).

### 4.3 Découpage Gratuit / Premium

| Capacité                               | Gratuit                   | Premium (Pass actif)                          |
| -------------------------------------- | ------------------------- | --------------------------------------------- |
| Génération de CV depuis Profil + Offre | Oui                       | Oui                                           |
| Templates                              | **1**                     | **Tous**                                      |
| Thème CV personnalisé                  | Non                       | Oui                                           |
| Graphismes avancés                     | Non                       | Oui                                           |
| Langue                                 | **FR seulement**          | **FR + EN**                                   |
| Variantes de CV                        | **1**                     | **Illimitées + bibliothèque**                 |
| Export                                 | **PDF basique**           | PDF complet + **.docx**                       |
| Score ATS                              | **Visible** (sans détail) | **Détail + mots-clés manquants + correctifs** |
| Lettre de motivation                   | Non                       | Oui                                           |
| Relecture IA                           | Non                       | Oui                                           |

Intention : le gratuit est un **vrai produit** (CV bien rédigé, propre, avec un score), moteur
de bouche-à-oreille et de SEO ; le premium vend de la **valeur de candidature**
(matching, lettre, déclinaisons), pas un déblocage artificiel.

**Template gratuit (D2 actée, 2026-10-19)** : l'unique Template gratuit est **« Moderne sobre »**
(neutre sectoriellement, pour servir les 4 personas), avec un **Thème CV figé quasi-monochrome
anthracite** — délibérément **pas** le vert `#38A169` de l'app, afin de ne pas recréer un effet
« gabarit de masse » (cf. anti-références §6.3).

### 4.4 Principe anti-ressentiment (règle produit non négociable)

> **Un CV déjà créé reste TOUJOURS consultable et téléchargeable, même après expiration du
> Pass.** Le Pass débloque la **génération et l'édition premium**, pas l'accès au travail
> existant.

Conséquence (**D1 actée, 2026-10-19**) : l'expiration ne supprime ni ne rend illisible aucun
document. Tout élément premium déjà produit (variantes au-delà de la première, document en EN,
template/thème premium, lettre) **reste consultable ET re-téléchargeable tel quel** (PDF et .docx) ;
re-télécharger un document existant **n'est pas** une action premium. Seules la **génération** et
l'**édition** premium se verrouillent : pour les actions neuves, l'utilisateur repasse aux
capacités gratuites.

### 4.5 Prérequis légaux et fiscaux AVANT tout encaissement réel

Dépendances **côté fondateur**, non techniques. Tant qu'elles ne sont pas levées, la bêta reste
gratuite (Stripe en mode test).

| #   | Prérequis                                            | Précision                                                                                                                        |
| --- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| L1  | **SIRET**                                            | Micro-entreprise                                                                                                                 |
| L2  | **CGV**                                              | Rédigées et acceptées à l'achat                                                                                                  |
| L3  | **TVA**                                              | Franchise en base de TVA (micro) ; mention **« TVA non applicable, art. 293 B du CGI »** sur les factures                        |
| L4  | **Renoncement au droit de rétractation de 14 jours** | Capture **explicite** au checkout (contenu numérique livré immédiatement)                                                        |
| L5  | **Conservation des factures 10 ans**                 | **Cloisonnée de l'effacement RGPD** : la suppression de compte (Art. 17) ne doit pas détruire les pièces comptables obligatoires |

---

## 5. Ubiquitous Language (extension)

Les termes V1 restent en vigueur : **Profil Maître, CareerPass, Offre / Analyse d'offre,
CV Généré, Import / Brouillon, Agent, Skills hard/soft, Evals** (cf. V1 §5).
La V2 **précise** deux d'entre eux et **ajoute** les suivants. Règle : un terme = un sens ;
les synonymes de la colonne « À éviter » ne sont pas employés dans le produit, les
contrats ni la documentation.

### 5.1 Précisions de termes V1

| Terme          | Précision V2                                                                                                                                                                                   |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CV Généré**  | Reste le **contenu** (texte structuré) produit par l'IA pour une Offre. Il ne contient **aucune information de forme**. Un CV Généré peut être rendu avec n'importe quel Template et Thème CV. |
| **CareerPass** | Reste le droit d'accès temporel. En V2, il est le support technique de la notion métier de **Pass** (ci-dessous). Un Pass = un CareerPass acheté.                                              |

### 5.2 Nouveaux termes

| Terme                    | Définition                                                                                                                                                                                                                                                                                                                                                                                                               | À éviter                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| **Template**             | Mise en page prédéfinie d'un CV ou d'une lettre, conçue pour un **secteur** et un **persona** (ex. corporate/sobre, moderne, tech, académique, créatif). Il définit la **structure** (disposition, hiérarchie, éléments graphiques disponibles), pas les couleurs ni les polices choisies par l'utilisateur. Identifié par `template_id`. Un Template s'applique à un CV et à sa Lettre de motivation de façon assortie. | « Modèle », « thème », « layout »                                              |
| **Thème CV**             | Ensemble des choix de **style** de l'utilisateur sur un document : **couleurs** et **polices**. Il est **propre au CV** et **indépendant de l'identité visuelle de l'application** (la couleur verte de l'interface n'est jamais celle du CV par défaut par héritage). Un Thème CV s'applique **par-dessus** un Template. Template + Thème CV = l'apparence complète.                                                    | « Thème » seul (ambigu avec l'interface), « skin », « couleurs de l'app »      |
| **Lettre de motivation** | Document rédigé par l'IA pour **une Offre précise**, à partir du Profil Maître et de l'Analyse d'offre. Elle partage le Template et le Thème CV du CV auquel elle est associée. Capacité **premium**.                                                                                                                                                                                                                    | « Cover letter », « courrier »                                                 |
| **Pack de candidature**  | Couple **CV (Variante) + Lettre de motivation** destiné à **une même Offre**, avec **même Template et même Thème CV**.                                                                                                                                                                                                                                                                                                   | « Dossier », « kit »                                                           |
| **Score ATS / Matching** | Indicateur chiffré (0-100 %) de l'**adéquation d'un CV avec une Offre**, accompagné de la liste des **mots-clés manquants**. Le **score** seul est gratuit ; son **détail** (critères, mots-clés manquants, correctifs proposés) est premium. C'est un **indicateur d'aide**, non une garantie de passage dans un outil de recrutement réel.                                                                             | « Note », « compatibilité ATS garantie »                                       |
| **Mot-clé manquant**     | Compétence, terme ou exigence présent(e) dans l'Analyse d'offre et **absent(e) ou insuffisamment présent(e)** dans le CV.                                                                                                                                                                                                                                                                                                | « Gap », « trou »                                                              |
| **Variante de CV**       | Version d'un CV **liée à une Offre** (ou à un usage : langue, secteur), issue d'une duplication ou d'une génération et ensuite adaptable. Plusieurs Variantes partagent le **même Profil Maître**. L'ensemble des Variantes d'un utilisateur constitue sa **Bibliothèque de CV**. Le gratuit autorise **1** Variante ; le premium un nombre **illimité**.                                                                | « Copie », « version » (seul), « duplicata »                                   |
| **Bibliothèque de CV**   | Espace où l'utilisateur retrouve, classe, duplique et ouvre toutes ses Variantes (évolution de « Mes CV » V1).                                                                                                                                                                                                                                                                                                           | « Dashboard », « historique »                                                  |
| **Langue du document**   | Langue (FR ou EN) dans laquelle un CV ou une Lettre est **rédigé et rendu**. Distincte de la langue de l'interface (qui reste française en V2).                                                                                                                                                                                                                                                                          | « Locale »                                                                     |
| **Pass**                 | Droit d'accès **premium** temporaire, acheté **une fois** (30 ou 90 jours), sans reconduction. Concrétisé par un **CareerPass**. Un Pass débloque la **génération et l'édition premium** ; à son expiration, l'utilisateur **conserve l'accès en lecture et en téléchargement** à tout ce qu'il a créé.                                                                                                                  | « Abonnement », « plan », « licence »                                          |
| **Freemium**             | Principe commercial : une **offre gratuite réelle** (§4.3) acquiert les utilisateurs ; les capacités **premium** sont réservées aux détenteurs d'un Pass actif.                                                                                                                                                                                                                                                          | « Essai gratuit » (il n'y a **pas** d'essai limité dans le temps)              |
| **Premium**              | Ensemble des capacités réservées à un Pass actif (§4.3).                                                                                                                                                                                                                                                                                                                                                                 | « Pro », « Plus »                                                              |
| **Relecture IA**         | Capacité **premium** : l'IA analyse un CV existant et propose des **suggestions d'amélioration** que l'utilisateur **accepte ou refuse** une à une. Elle **ne modifie jamais le CV sans validation**. Distincte de la **génération** (qui crée un CV depuis le Profil Maître et une Offre) et du **Score ATS** (qui mesure l'adéquation à une Offre).                                                                    | « Correction », « audit »                                                      |
| **Rendu serveur**        | Production du fichier PDF **côté serveur**, de façon **fidèle et déterministe**. Remplace l'impression par le navigateur de la V1. Contrainte produit ; son implémentation relève de `/archi`.                                                                                                                                                                                                                           | « Impression », « export navigateur »                                          |
| **Export**               | Production d'un fichier téléchargeable d'un document : **PDF** (gratuit en version basique, complet en premium) ou **.docx** (premium, éditable).                                                                                                                                                                                                                                                                        | « Téléchargement » (désigne l'action de l'utilisateur, pas le fichier produit) |
| **Graphismes avancés**   | Éléments visuels au-delà du texte : **colonnes, barres de niveau, icônes**. Premium. Toujours **accompagnés** de l'information en texte lisible.                                                                                                                                                                                                                                                                         | « Décorations »                                                                |
| **Document existant**    | Tout CV, Variante ou Lettre déjà créé par l'utilisateur. Toujours consultable et téléchargeable (§4.4).                                                                                                                                                                                                                                                                                                                  | « Archive »                                                                    |

### 5.3 Relations structurantes (vue métier)

- Un **Profil Maître** produit, pour une **Offre**, un **CV Généré** (contenu) ; ce contenu
  devient une **Variante de CV**.
- Une **Variante** est rendue avec **un Template + un Thème CV + une Langue du document**.
- Une **Offre** peut avoir **une Variante, une Lettre de motivation, un Score ATS** ; ensemble
  CV + Lettre = **Pack de candidature**.
- L'**Analyse d'offre** est la **source commune** du Score ATS, de la Lettre et de la
  Relecture orientée offre.
- Un **Pass** conditionne **la création et l'édition premium**, jamais l'accès aux
  **Documents existants**.

---

## 6. Design & marque

> Section consommée par Impeccable (ADR 0001). Elle complète l'identité V1 (anthracite
> `#2D3748`, vert menthe `#38A169`, Inter, logo « T Architectural »), qui reste celle de
> **l'application**.

### 6.1 Register : `product`

Talentious est un **outil** : le design **sert le produit** (clarté des parcours, confiance,
efficacité), il n'est pas le produit.

**Nuance essentielle** : la **sortie** (le CV et la lettre) est, elle, un **artefact expressif à forte
exigence graphique**. Deux espaces à ne pas confondre :

- **L'interface de l'app** : sobre, fonctionnelle, aux couleurs de la marque Talentious.
- **Le document produit** : pensé comme une pièce de communication personnelle, avec son
  propre langage visuel (Templates, Thème CV), **indépendant de la marque Talentious**.
  Le CV de l'utilisateur ne porte pas l'identité de l'app.

### 6.2 Brand Personality

**Trois mots : professionnel, rassurant, net.**

**Ton** : celui d'un bon conseiller en recrutement. Direct, bienveillant, sans jargon ni
jeu de mots. Il tutoie ou vouvoie de façon constante (à fixer en `/archi` côté contenu).
Il **explique ce qui se passe** (ce qui est gratuit, ce qui est payant, ce que
l'IA propose) et ne presse jamais l'utilisateur. Il valorise le candidat sans promesses
irréalistes (jamais « décrochez l'emploi garanti »).

Traduction concrète : transparence tarifaire, messages d'erreur humains, aucune
pression artificielle, pas de ton « coach de vie » ni de ton « startup exubérante ».

### 6.3 Anti-références (ce que l'interface ET les templates ne doivent PAS évoquer)

Fondées sur la veille légère (oct. 2026). Les tarifs cités sont indicatifs, rapportés par
des sources tierces.

**Patterns commerciaux et d'interface à proscrire**

| Référence                                                                  | Ce qu'on refuse                                                                                                                                            | Pourquoi                                                                  |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| **Zety** et **Resume.io** (parcours d'essai)                               | L'**essai à bas prix qui bascule en abonnement** (ordre de grandeur rapporté : 2-3 $ pour 7-14 jours, puis ~24 $ récurrents), avec résiliation peu lisible | Source majeure de plaintes ; contraire au principe « zéro piège »         |
| **Jobscan** (tarification)                                                 | Un score de matching comme **produit à abonnement élevé** (≈50 $/mois rapporté)                                                                            | Notre score est offert comme teaser ; la valeur est dans l'accompagnement |
| Pattern « paywall au téléchargement » (courant dans les générateurs de CV) | Faire créer, éditer puis **bloquer au dernier clic**, après investissement de l'utilisateur                                                                | Contraire au principe anti-ressentiment (§4.4) : le gratuit reste réel    |
| Pattern « urgence artificielle »                                           | Compte à rebours, « offre expire dans 10:00 », fausse rareté                                                                                               | Incompatible avec « rassurant »                                           |

**Esthétiques à proscrire (interface)**

- **Canva (parcours CV)** : l'interface « éditeur graphique » surchargée, avec un menu
  d'éléments décoratifs, des polices et images payantes en cours de route. Talentious n'est
  pas un outil de design libre : il **guide** l'utilisateur vers un bon CV.
- L'esthétique **« formulaire administratif »** (type Europass ou Cerfa) : fonctionnelle mais
  froide, elle contredit « rassurant ».
- Les interfaces **« coach / gamification »** : jauges motivantes, confettis, badges.

**Esthétiques à proscrire (templates CV)**

- Le CV **infographique à la Canva/Enhancv** : photo en grand, pastilles, barres de
  compétences décoratives, nuages d'icônes. Ces CV passent mal en lecture rapide et les
  barres ne disent rien de précis. **Règle** : les barres de niveau et icônes sont
  **optionnelles**, **absentes des Templates sobres (corporate, académique)** et
  **ne remplacent jamais** l'information écrite.
- Le CV « **Word années 2000** » : Times New Roman, puces uniformes, interlignage serré, titres soulignés.
- Le CV **« gabarit de masse »** : le même rendu reconnaissable de tous les candidats
  d'un même outil (effet « on voit que c'est un modèle »). Chaque Template doit avoir une
  personnalité propre, liée à son persona.
- Le **template qui affiche la marque Talentious** (filigrane, pied de page publicitaire)
  dans un CV exporté, y compris en gratuit. _(Règle **actée le 2026-10-19** : aucune marque visible sur le document ; une métadonnée PDF invisible `Creator: Talentious` est tolérée. Cf. §7, D6.)_

### 6.4 Principes de design à décliner par `/impeccable`

- Lisibilité d'abord : hiérarchie typographique nette, marges respirantes, contraste conforme.
- Sobriété par défaut ; l'expressivité s'obtient par le choix du Template, pas par l'accumulation.
- Transparence : le **statut gratuit/premium** de chaque fonction est visible **avant** l'action,
  jamais découvert après.
- Accessibilité : contrastes et tailles de police minimales appliqués aussi aux Templates
  (un Thème CV ne doit pas permettre un contraste illisible).

---

## 7. Décisions ouvertes restantes

Le cadrage est **suffisant pour lancer `/archi`** sur les chantiers socle (Rendu serveur,
Thème CV découplé, Templates). Les points suivants ne bloquent pas ce démarrage mais doivent
être **tranchés par le fondateur** avant le chantier concerné. Aucune réponse n'a été devinée.

### 7.0 Décisions tranchées (actées le 2026-10-19)

- **D1 — Expiration du Pass / éléments premium existants : ACTÉ.** Lecture **et** téléchargement
  conservés tels quels pour tout document déjà créé (re-télécharger n'est pas une action premium) ;
  seules la génération et l'édition premium se verrouillent (retour aux capacités gratuites pour le
  neuf). Détaillé en §4.4.
- **D2 — Template gratuit : ACTÉ.** « Moderne sobre », Thème CV figé quasi-monochrome anthracite
  (pas le vert de l'app). Détaillé en §4.3.
- **D6 — Marque sur exports gratuits : ACTÉ.** Aucune marque visible sur le document ; métadonnée
  PDF invisible tolérée. Détaillé en §6.3.

### 7.1 Décisions encore ouvertes

| #       | Question                                                                                                                                                                                                                                                                                                                                                                                                     | Pourquoi c'est important                                                                                                                                                                                                                                                                                                   | Chantier concerné                                                                                | Orientation possible (non actée)                                                                                                                                                                                                                                                                   |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **D3**  | **Le Score ATS gratuit est-il limité en volume ?** (ex. un score par Offre, nombre par jour)                                                                                                                                                                                                                                                                                                                 | Maîtrise du coût IA du teaser gratuit (économie solo)                                                                                                                                                                                                                                                                      | Score ATS                                                                                        | Limite raisonnable à définir avec le coût réel mesuré                                                                                                                                                                                                                                              |
| **D4**  | **Achat d'un Pass pendant qu'un Pass est déjà actif** : cumul des durées, ou refus ?                                                                                                                                                                                                                                                                                                                         | Évite les achats « perdus » et les litiges                                                                                                                                                                                                                                                                                 | Monétisation                                                                                     | Cumul                                                                                                                                                                                                                                                                                              |
| **D5**  | **Politique de remboursement**, hors droit de rétractation (renoncé à l'achat) : cas d'échec technique, double paiement                                                                                                                                                                                                                                                                                      | Le renoncement n'exclut pas la réparation d'un dysfonctionnement                                                                                                                                                                                                                                                           | CGV (L2)                                                                                         | Remboursement en cas de défaut avéré                                                                                                                                                                                                                                                               |
| **D7**  | **Lettre de motivation en EN** : suit-elle la Langue du document du CV (donc premium comme le CV en EN) ? **Génération EN** : à partir d'un Profil Maître FR, l'IA traduit-elle le contenu ou le rédige-t-elle à nouveau en visant une Offre EN ?                                                                                                                                                            | Définit l'expérience multilingue et la qualité attendue                                                                                                                                                                                                                                                                    | Multilingue, Lettre                                                                              | Même règle que le CV ; rédaction en visant l'Offre                                                                                                                                                                                                                                                 |
| **D8**  | **Fidélité du .docx** : le .docx est-il un export « contenu structuré et éditable » (mise en forme simplifiée) plutôt qu'une copie exacte du PDF ?                                                                                                                                                                                                                                                           | Évite une promesse impossible ; cadre l'attente utilisateur                                                                                                                                                                                                                                                                | Export .docx                                                                                     | Mise en forme simplifiée assumée et expliquée à l'utilisateur                                                                                                                                                                                                                                      |
| **D9**  | **Portée de la Relecture IA** : une relecture par document, ou illimitée avec Pass actif ? Porte-t-elle sur la forme (lisibilité) ou uniquement sur le contenu ?                                                                                                                                                                                                                                             | Maîtrise des coûts IA, clarté de la promesse                                                                                                                                                                                                                                                                               | Relecture IA                                                                                     | Contenu seul ; illimitée tant que le Pass est actif                                                                                                                                                                                                                                                |
| **D10** | **Positionnement du Score ATS** : formulation exacte de l'avertissement (« indicateur d'aide, non garantie ») dans l'UI et les CGV                                                                                                                                                                                                                                                                           | Éviter une promesse trompeuse (RGPD/consommation)                                                                                                                                                                                                                                                                          | Score ATS, CGV                                                                                   | ✅ TRANCHÉE 2026-11-08 (formulation C) : « Score indicatif : il compte les mots-clés de l'offre présents dans ton CV pour t'aider à l'ajuster. Il ne garantit pas le passage d'un filtre ATS réel. » Affichée à côté du score (M5-T14) ; à reprendre aux CGV                                                                                                                                                                                                                                                              |
| **D11** | **Registre de langue (tu/vous)** dans l'interface                                                                                                                                                                                                                                                                                                                                                            | Cohérence de marque                                                                                                                                                                                                                                                                                                        | Design/contenu                                                                                   | À fixer avant les pages de vente premium                                                                                                                                                                                                                                                           |
| **D12** | **Recommandations de progression** : à partir des **mots-clés manquants** du Score ATS, proposer des axes d'amélioration (compétences à acquérir, **certifications à passer**, formations) — au-delà de _lister_ les manques ? Sous-questions : périmètre (V2 ou post-V2) ? source des recommandations (catalogue **curé/déterministe** vs **LLM** vs **API de formations externes**) ? gratuit ou premium ? | Différenciateur fort (passer de « ton CV matche à 54 % » à « voici comment progresser ») ; mais engage une **responsabilité de conseil** (pertinence/qualité) et un **coût** (si LLM/API) ; doit rester **DISTINCT de la Relecture IA** (qui reformule le CV existant — D9 « contenu seul » — pas le parcours de carrière) | Score ATS (détail) ; **nouveau chantier « Recommandations »** ; frontière avec Relecture IA (M7) | Non actée. Formalisée à la demande fondateur (2026-11-08). Pistes : probable **post-V2** (charge) ; démarrer **curé/déterministe** (recommandations tirées des `requirement` manquants, mappés à un petit référentiel maison) **avant** tout LLM, pour la maîtrise du coût et de la responsabilité |

### Questions qui relèvent de `/archi` (hors Bible, listées pour traçabilité)

Rendu serveur (technologie, coût, résidence UE), modèle de données du Thème CV et des
Variantes, calcul du Score ATS (méthode, reproductibilité), génération .docx, migration de
`template_id`, impact sur l'architecture des agents (lettre, relecture, traduction).

### Statut global

**Bible VALIDÉE (2026-10-19) — prête pour `/archi` sur le socle.** D1, D2 et D6 (les plus
structurantes) sont tranchées (§7.0). Les décisions restantes (D3-D5, D7-D11) sont à instruire
en parallèle, chacune avant son chantier.

---

_Sources de la veille marché (oct. 2026, indicatives, majoritairement déclaratives) :
avis et comparatifs sur les pratiques de facturation de Zety et Resume.io ; comparatifs
sur Canva, DoYouBuzz, CVdesignR et Enhancv (guide Enhancv FR) ; comparatifs Jobscan,
Rezi, Resume Worded (Rezi et Resume Worded proposent un score gratuit limité, Jobscan un
plafond de scans gratuits), qui confirment le score de matching comme norme attendue,
généralement avec détail réservé aux offres payantes. Un des guides consultés indique
qu'Enhancv ne propose pas d'outil de compatibilité ATS ; non vérifié de façon indépendante._
