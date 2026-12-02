# Handoff 2026-12-02 (fin de session) : statut des jobs outbox + correctifs securite

Etat verifie le 2026-12-02 vers 16:35 UTC. Le chemin de statut des jobs (job_audit, trigger, event_queue, stream, post-processor) marche de bout en bout en prod sur ranking, preuve par un job de test (voir section 3). Tout est merge et deploye. Restent des verifications et des suivis (sections 4 et 5).

## 1. Ce qui est fait (merge et deploye)

| PR | Objet | Merge |
| :--- | :--- | :--- |
| api-gateway #133 | `HelperModule` (routes `/helpers/tokens/*`) charge seulement en `development` et `local`. Effet : le panneau admin de nativapp ne marche plus que contre une gateway dev ou locale | `18b98e0` |
| ms-user #99 | `ListUsers` derriere `GrpcInternalGuard` | `4a690cc` |
| post-processors-runner #86 | Bug A : user, post, storage, ranking lisent `getEventStreamName(...)` (prefixe `stream:`) | `5d32104` |
| npm-packages #329 | Bug B : `JobOutboxFailedPostProcessor` accepte `:job:outbox:failure` et met FAILED une ligne PENDING ou COMPLETED. `@volontariapp/post-processors` 3.7.4 publie | `ca73b83` |
| post-processors-runner #87 | `post-processors` 3.7.4 dans les 6 runners, et tous les `@volontariapp/*` a la derniere version (sinon deux copies de `database`, 3.13.2 et 3.15.1) | `61c354c` |
| post-processors-runner #88 | Bug C : le DataSource du bridge Postgres de ranking, storage, post et social declare `EventQueueModel` et `JobsOutboxModel` | `67df527` |
| meta #66 | Skills `volontariapp-trace-async-flow` et `volontariapp-pr-tools`, correctif `scripts/pr-retrigger.sh` | `aacc7f0` |

Images en prod a 16:35 : ranking, storage, post, social en `sha-67df527` ; user, event en `sha-61c354c` (non touches par #88). Aucune erreur `No metadata for` ni `Failed to process JOB_OUTBOX` dans les 6 post-processors sur les 30 dernieres minutes.

Redis prod : groupes `post-processor-<d>` crees a `$` sur les 8 streams `stream:{ranking,storage,user,post}:job:outbox:{success,failure}` AVANT le deploiement de #86 (backlog non rejoue). Un consommateur par stream, `lag 0`, `pending 0` au dernier controle.

Verrou STOP : leve par le Lead Dev (`stop-rule-guard.sh release`) apres publication de 3.7.4.

## 2. Les trois bugs (pour comprendre)

- **A** : le pusher ecrit `stream:<d>:job:outbox:*` ; quatre runners lisaient sans le prefixe. Ni suppression des jobs reussis ni traitement des echecs depuis toujours pour ces domaines. Explique les ~248 000 lignes COMPLETED de `ms-ranking` (purgees depuis).
- **B** : `shouldProcess` attendait `:failed` (le trigger emet `:failure`), et l'UPDATE exigeait PENDING alors que le dispatcher a deja mis COMPLETED au push BullMQ.
- **C** : les post-processors de job sont construits sur `dbProvider.getDriver()` (bridge), pas sur le DataSource Nest. Ranking, storage, post et social l'enregistraient sans entites : `EntityMetadataNotFoundError: No metadata for "JobsOutboxModel"`. Masque par A. Les E2E ne couvrent pas ce chemin.

## 3. Preuve en prod (ranking)

Job insere dans `jobs_outbox` de `ms-ranking` : `type = 'test.forced-failure'`, `target = 'ranking-queue'`, `emitter = 'ms-ranking'`. `RankingWorker` leve `Unhandled job type` sans rien ecrire. Resultat apres #88 : la ligne passe FAILED en 10 s. Les 3 messages du premier essai (bloques par C, sur le consommateur d'un pod supprime) ont ete reclaimes par la boucle de claim du nouveau pod puis acquittes : la reprise apres redemarrage marche aussi. Lignes de test supprimees (jobs_outbox, job_audit, event_queue). Les entrees du stream restent, acquittees.

Recette pour refaire le test sur un autre domaine (base `ms-<d>`, queue = `target` d'un worker de ce domaine) :

```sql
insert into jobs_outbox (type, emitter, target, payload, scheduled_at, "emitterId", updated_at)
values ('test.forced-failure', 'ms-<d>', '<queue>', '{"test": "verification"}'::jsonb, now(), uuid_generate_v4(), now())
returning id;
-- puis : select status from jobs_outbox where id = '<id>';  -- attendu FAILED en moins de 2 min
-- nettoyage : event_queue ("emitterId" = id), job_audit (job_id = id), jobs_outbox (id)
```

Verifier avant que le worker du domaine leve bien une erreur sur un type inconnu (vrai pour ranking : `ranking.worker.ts`, `Unhandled job type`).

## 4. A verifier a la reprise

1. Rejouer le test de la section 3 sur storage, post ou social (C y etait aussi, pas encore prouve en prod).
2. Chemin succes : sur un domaine avec du trafic de jobs, les lignes `jobs_outbox` COMPLETED ne doivent plus s'accumuler.
3. Logs des 6 post-processors : toujours aucune `No metadata for` / `Failed to process JOB_OUTBOX`.
4. DLQ `stream:<d>:job:outbox:*-dlq` vides.
5. Skill `volontariapp-trace-async-flow` : ajouter le bug C (section 4 de la skill) et passer A et B de "en cours" a "deploye".
6. Worktree oublie d'une session precedente : `/Users/victoragahi/Developer/meta/.worktrees/pp-job-stream-prefix` (branche de #86, mergee) a supprimer.

### Resultat de la reprise (2026-12-02, 21:30 UTC)

1. Test d'echec force : storage et post passent FAILED en moins de 10 s (C prouve). **Social et user echouent : bug D** (`No mapping registered from JobsOutboxModel to JobsOutboxEntity`, voir la skill). Corrige par `npm-packages` #330 (`outbox` 0.11.3, `post-processors` 3.7.5) et `post-processors-runner` #90 (`sha-98c82ef`, deploye) : test refait, user et social passent FAILED en moins de 5 s. Toutes les lignes de test sont nettoyees (storage, post, social, user).
2. Non prouvable par du trafic : aucun `job_audit` en 24 h hors tests. Le chemin succes n'utilise pas le mapping, donc D ne le touche pas.
3. Hors tests, 0 `No metadata for` / `Failed to process JOB_OUTBOX` sur 4 h. Les erreurs D de social et user viennent des tests.
4. Aucune cle `*job*outbox*-dlq`. Mais `stream:{social,user}:job:outbox:failure` gardent 3 messages `pending` chacun (bug E) : sans effet, les lignes sont supprimees ; ils ont ete reclames et acquittes au redemarrage des pods par #90 : `pending 0` partout a 21:30.
5. Fait (PR meta #68), avec D, E et le reaper.
6. Fait : worktree et branche locale supprimes.

## 5. Suivis non commences

- **FAILED a chaque tentative** : `BaseWorker.recordAuditFailure` (npm-packages `workers`) ecrit `job_audit FAILED` a chaque tentative BullMQ (3 par defaut). Un retour FAILED peut partir vers le client pour la tentative 1 d'un job qui reussit ensuite. Decision a prendre : ne traiter que la derniere tentative.
- **Groupe ws** `stream:ws:jobs-outbox-success` : n'a jamais rien recu. Pas etudie ; probablement le meme genre de probleme de nom (inference non verifiee).
- **Reaper** : constate en prod sur post, la ligne FAILED revient en PENDING environ 70 s apres, puis COMPLETED (moins de 15 min, attempts sous 5), sans re-execution : le re-`add` BullMQ du meme `jobId` est ignore (`removeOnFail: false`). A garder en tete si `removeOnFail` change un jour.
- Encore en francais : les `ARCHITECTURE.md` des services, les pages numerotees du repo docs.
- Licence : profil d'org "All rights reserved" contre `meta/LICENSE` MIT.

- **Bug E** (file de retry indexee par groupe, partagee entre post-processors du meme domaine) : non corrige, voir la skill.

## 6. Pieges rencontres

- `gh` recent ajoute un bloc `hint:` apres le JSON de `gh api` / `gh pr view` : filtrer avec `head -1` avant `jq` (corrige dans `pr-retrigger.sh`).
- Runners : sans le label `docker-and-e2e`, l'E2E est SKIPPED et la CI reste verte.
- npm-packages : poser un label relance tout le pipeline ; deux runs paralleles donnent un `409 Conflict` sur la snapshot, sans consequence.
- Monter un seul `@volontariapp/*` dans un consommateur cree des doublons, car les packages epinglent des versions exactes entre eux : monter l'ensemble (`yarn up '@volontariapp/*'`) puis `yarn dedupe '@volontariapp/*'`.
- Le Watchman local est casse (`libglog` manquante) : lancer jest avec `--watchman=false`.
- zsh ne decoupe pas une variable non quotee : `${=var}` pour passer plusieurs arguments.
