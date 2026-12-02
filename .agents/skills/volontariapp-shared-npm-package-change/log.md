# Historique

## 2026-12-02

- **Vérification** - README des packages alignés sur le code (npm-packages #328) : écarts README/code retirés (claude-code/agent)

## 2026-11-08

- **Vérification** - session du 2026-11-08 soir : GetSearchExclusions en un appel, rampe events-list-app, plafond 200 req/s sur 14 vCPU, label docker-and-e2e, conflit de sync proto (claude-code/agent)
- **Leçon** - Une PR de sync proto peut entrer en conflit de version avec une PR fusionnee avant elle (pitfall) (claude-code/agent)
- **Vérification** - contracts: ajout des types Web GetActiveUserLocations, bump patch propage aux dependants, regles inchangees (claude-code/agent)
- **Leçon** - Types web de requete et de reponse dans la meme publication (rule) (claude-code/agent)
- **Vérification** - domain-ranking: ajout de listActiveCells et findUpdatedSince, procedure et regles inchangees (claude-code/agent)

## 2026-11-07

- **Leçon** - Une seule copie de @volontariapp/database apres un bump de domain-* (pitfall) (Claude)
- **Leçon** - Un sous-agent partage le verrou STOP de sa session (pitfall) (Claude)

## 2026-11-06

- **Leçon** - Lever le verrou: npm view sur chaque package bumpé du commit de merge (rule) (claude-code/agent)
- **Leçon** - Deux copies de @volontariapp/database dans un consommateur (pitfall) (claude-code/agent)
- **Leçon** - Miroir Yarn en retard sur un package fraîchement publié (pitfall) (claude-code/agent)

## 2026-11-05

- **Leçon** - Après un yarn up, chercher tout paquet @volontariapp en double, pas seulement database (pitfall) (claude-code/claude-opus-5-5)
- **Leçon** - Le garde-fou du STOP ignore les worktrees sous .worktrees/ (pitfall) (claude-code/claude-opus-5-5)
- **Leçon** - Le mandat d'orchestrateur ne suffit pas au classifieur de permissions (rule) (claude-code/claude-opus-5-5)

## 2026-11-04

- **Leçon** - Bumper un domain-* sans bumper la dependance directe a database duplique le package (pitfall) (claude-code/claude-opus-5-5)
- **Leçon** - Orchestrateur autonome mandate : levee du verrou STOP (decision) (claude-code/agent)
- **Leçon** - consumers.py lit les checkouts locaux, pas origin/main (pitfall) (claude-code/agent)
- **Vérification** - npm-packages ci.yml: notify-ready job and labeled-trigger consequences documented; the other flagged files are version and changelog bumps by others, not reviewed (claude-code/agent)

## 2026-11-02

- **Vérification** - catalogue: errors 0.7.0 (+isInfrastructureError), post-processors 3.4.6; bump en cascade relu (claude-code/agent)

## 2026-11-01

- **Vérification** - relu: aucun changement requis, nouvelle dependance workspace entre post-processors et errors, yarn.lock mis a jour par yarn install (claude-code/agent)
- **Vérification** - relue: catalogue des packages realigne sur les package.json (18 versions perimees corrigees, verifie par script, 0 ecart restant); shared: ajout src/scoring (computeEventScoring); domain-social: ParticipationService.isEventCreator (claude-code/agent)
- **Leçon** - Tests de delai : horloge manuelle, jamais de vraies attentes (rule) (claude-code/agent)
- **Vérification** - 202162a3 : ligne Notification (job notify-ready, pr-ready-notify.yml, canal backend) ajoutee au tableau CI ; bumps de ec4945d3, cfcaf9bc et 9b6be88a conformes au flux changeset decrit (claude-code/agent)
- **Leçon** - Tests unitaires de database bloques par le globalSetup (pitfall) (claude-code/agent)
- **Leçon** - Changement npm-packages en dernier quand des agents travaillent sur les consommateurs (rule) (claude-code/agent)

## 2026-11-03

- **Leçon** - Surcharge de toEntity sans toEntities (pitfall) (claude-code/agent)
- **Leçon** - Monter outbox et messaging avec les paquets domain-* chez le consommateur (rule) (claude-code/agent)
- **Leçon** - Lancer changeset version APRES le rebase sur origin/main (rule) (claude-code/agent)

## 2026-10-30

- **Vérification** - Vérification changements npm-packages pour scoring (claude-code/agent)

## 2026-10-29

- **Vérification** - Relu les bumps de version et changelogs regeneres par changeset apres fusion de main (database minor, outbox patch, dependants en patch) : aucune regle, chemin ou commande de la skill concernee. (claude-code/agent)
- **Vérification** - Relu les bumps changeset de cette branche : changeset database minor et outbox patch, bump automatique des dependants ; la regle du STOP a ete suivie (build, tests, lint, changeset version puis arret). (claude-code/agent)

## 2026-10-28

- **Vérification** - catalogue: versions relevees le 2026-10-28, ajout de domain-ranking et storage-pipeline (claude-code/claude-sonnet-5-5)

## 2026-10-19

- **Leçon** - Erreurs tsc fantomes apres un yarn up : supprimer le cache incremental (pitfall) (claude-code/agent)
- **Leçon** - Apres yarn up, verifier qu'une seule copie de @volontariapp/database subsiste (rule) (claude-code/agent)
- **Leçon** - Un nouveau paquet domain-* suit la forme des autres domaines (rule) (human:victor)

## 2026-10-18

- **Vérification** - contracts/src/gateway ecrit a la main, le reste genere depuis les proto: confirme par le Lead Dev le 2026-10-18 (claude-code/sonnet-5-5)

## 2026-10-17

- **Vérification** - Lecon: sous-agent en parallele sur un depot consommateur peut contourner le hook STOP via heredoc Bash (claude-code/agent)
- **Leçon** - Sous-agent en parallele sur un depot consommateur apres edition de npm-packages (rule) (claude-code/agent)
- **Vérification** - Verifie: bump shared 0.16.0 et messaging 2.27.0 propage un patch a 11 dependants (auth, database, domain-*, outbox, post-processors, storage-pipeline, workers); procedure inchangee (claude-code/agent)
- **Vérification** - Piege: migrations de test domain-* perimees vs ms-*; bump propage un patch aux dependants (claude-code/agent)
- **Vérification** - ticket 5.11: contrat EventDTO (coverUrl, CoverStatusWeb) et bump de versions; regles inchangees (claude-code/agent)

## 2026-10-16

- **Vérification** - contracts 4.7.0: media et mediaStatus optionnels sur PostWeb (url calculee par la gateway), meme motif que avatarUrl; aucune regle modifiee (claude-code/agent)
- **Vérification** - contracts 4.6.0: avatarUrl optionnel sur UserWeb et UserPublicWeb, lecon ajoutee (claude-code/agent)
- **Leçon** - Les types web de la gateway sont ecrits a la main dans contracts, a tenir alignes avec les DTO (rule) (claude-code/agent)
- **Vérification** - domain-storage 0.12.0: sous-chemin ./enums, catalogue mis a jour, storage-pipeline 0.3.4 (claude-code/agent)
- **Leçon** - domain-storage: importer par sous-chemin dans les services sans typeorm (rule) (claude-code/agent)
- **Vérification** - storage-client 0.3.0: relais des erreurs metier de ms-storage, isStorageUnavailable et StorageUnavailableError; ligne ajoutee au catalogue (claude-code/sonnet-5-5)
- **Vérification** - contracts: le module storage est exporte a la racine (src/index.ts), bump 4.5.0 et patchs en cascade (claude-code/sonnet-5-5)
- **Vérification** - contracts: src/gateway est ecrit a la main (types Request/WebResponse partages gateway et front), ajout du module gateway/storage (claude-code/sonnet-5-5)

## 2026-10-15

- **Vérification** - Export models and repositories from root of domain-storage (process:export-domain-storage-root)
- **Vérification** - Separate unit and integration Jest configs in storage-pipeline (process:agent)
- **Vérification** - Storage pipeline and domain-storage updates (process:agent)

## 2026-10-14

- **Vérification** - Storage wave 2 package updates (agent:antigravity)
- **Vérification** - Bump logger to 0.4.0 (claude-code/agent)
- **Vérification** - Bump logger to 0.3.1 across npm-packages (claude-code/agent)

## 2026-10-13

- **Vérification** - monitoring 2.2.0: echantillonnage, environnement et arret propre documentes dans trace-async-flow (claude-code/agent)
- **Vérification** - Tache 2.11: restauration du contexte de trace (BaseWorker, SinglePostProcessor, BatchPostProcessor) via runInTraceContext / runBatchInTraceContext de database (claude-code/agent)
- **Vérification** - GatherStateMetadata.traceparent devient requis (lignes anterieures sans le champ: normalizeTraceparent) (claude-code/agent)
- **Vérification** - Relu apres bump database 3.7.0 et cascade des dependants: aucune regle ne change (claude-code/agent)
- **Vérification** - Relu apres traceparent requis sur RedisEventMessage et createFollowUp: aucune regle de la skill ne change (claude-code/agent)
- **Vérification** - Pieges locaux: dist perime (erreurs ESLint error typed), null vs undefined des colonnes nullable, base de tests d'integration (claude-code/agent)
- **Vérification** - Changeset sans TTY (ecrire le .md), verifier le bump vs origin/main avant version, propagation patch aux dependants, check-changelogs muet tant que non commite (claude-code/agent)
- **Vérification** - lecons: precision que l'exemple ms-event n'est verifie qu'en local (claude-code/agent)
- **Vérification** - worker-event: resolution retiree, alignement par versions (domain-event 3.10.1); lecons corrigees (pas de resolutions) (claude-code/agent)
- **Vérification** - Etape yarn up: controle des copies multiples de @volontariapp/database (regression e2e ms-event), regle consignee (claude-code/agent)
- **Leçon** - Apres yarn up dans un consommateur, verifier qu'il n'y a qu'une copie de @volontariapp/database (rule) (claude-code/agent)
- **Vérification** - Relu apres bump de versions (messaging 2.24.0 et dependants) par changeset : skill inchangee (claude-code/agent)
- **Vérification** - Relu apres bump domain-event 3.10.0 par changeset : workflow STOP inchange, aucun changement (claude-code/agent)

## 2026-10-11

- **Vérification** - Bumps de versions pour la purge des domaines dans le chantier de suppression de compte (claude-code/agent)
- **Vérification** - Resync apres lint-staged, phase 1 suppression de compte (claude-code/agent)
- **Vérification** - Phase 1 suppression de compte: bumps shared/messaging/domain-user, dependance workspace outbox, bumps induits (claude-code/agent)
- **Leçon** - Dépendance workspace ajoutée et bumps induits (pitfall) (claude-code/agent)

## 2026-10-08

- **Vérification** - Bump versions for event.finished contracts and models (claude-code/agent)

## 2026-10-07

- **Vérification** - Bump versions et changelogs suite aux events event_social.wished/unwished (claude-code/agent)
- **Vérification** - Patch messaging gather completion streams and bump packages (claude-code/agent)
- **Vérification** - Added user.badge_awarded contracts and version bump (agent:antigravity)
- **Leçon** - yarn build (nest build) ne compile pas les specs : verifier avec tsc (rule) (claude-code/agent)
- **Leçon** - Bump consommateurs : pre-push, watchman, ordre des commits (rule) (claude-code/agent)
- **Leçon** - Le verrou STOP survit a la publication dans la meme session (rule) (claude-code/agent)
- **Leçon** - Bump logger : contracts* tire les protos en cours (rule) (claude-code/agent)
- **Leçon** - Bump changeset en cascade et lint hors workspace (rule) (claude-code/agent)
- **Vérification** - paths elargis aux package.json, CHANGELOG.md et yarn.lock des packages (bumps changesets en cascade sur les dependants internes) (claude-code/agent)

## 2026-10-06

- **Vérification** - ajout de la regle sur le CHANGELOG des versions publiees (claude-code/claude-sonnet-5-5)
- **Leçon** - Ne jamais reecrire l'entree CHANGELOG d'une version deja publiee (rule) (claude-code/agent)
- **Vérification** - ajout des lecons : typeorm duplique par peers, branches empilees (claude-code/claude-sonnet-5-5)
- **Leçon** - Avant de pousser une branche empilee, verifier l'etat de la PR de base (rule) (claude-code/agent)
- **Leçon** - typeorm est duplique par jeu de peers : types incompatibles entre un domaine et database/outbox (rule) (claude-code/agent)
- **Vérification** - ajout de la regle changeset version / GITHUB_TOKEN (claude-code/claude-sonnet-5-5)
- **Leçon** - yarn changeset version exige GITHUB_TOKEN et le changeset deja pousse (rule) (claude-code/agent)
- **Vérification** - nettoyage de lessons.md apres ajout de la regle de merge (claude-code/claude-sonnet-5-5)
- **Vérification** - ajout de la regle de merge (revue obligatoire, --auto) (claude-code/claude-sonnet-5-5)
- **Leçon** - Merge d'une PR de npm-packages : revue obligatoire, utiliser --auto (rule) (claude-code/agent)
- **Vérification** - retrait de la lecon sur le bump des dependances internes (demande annulee par l'utilisateur) (claude-code/claude-sonnet-5-5)
- **Vérification** - regle ajoutee : bump patch des dependances internes workspace:* d'un package modifie (claude-code/claude-sonnet-5-5)
- **Leçon** - Bump patch des dependances internes workspace:* d'un package modifie (rule) (claude-code/agent)
- **Vérification** - contenu des CLAUDE.md des repos rapatrié (fiches par service, carte des routes), sources repointées vers le code (claude-code/claude-opus-5-5)
- **Vérification** - CI réelle (snapshot -snap-sha, changeset version, release), catalogue des packages et écarts README, consumers.py (claude-code/claude-opus-5-5)
- **Vérification** - migration au format OKF v0.2 (setup agentique repris d'Aureum, multi-repo) (claude-code/claude-opus-5-5)
