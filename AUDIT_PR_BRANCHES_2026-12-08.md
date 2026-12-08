# Audit des PR et des branches GitHub — 2026-12-08

Périmètre : les 14 dépôts du compte `oliviera999`, soit 748 branches et 1 441 PR. Lecture seule : rien n'a été fermé, supprimé ni poussé.

## 1. Vue d'ensemble

| Dépôt | PR fusionnées | PR fermées sans fusion | PR ouvertes | Branches (hors défaut) | Supprimables |
|---|---|---|---|---|---|
| ForetMap | 777 | 72 | 3 | 274 | 269 |
| mood_prod | 207 | 5 | 0 | 144 | 141 |
| n3_firmwires | 134 | 0 | 0 | 112 | 108 |
| n3_serveur | 123 | 1 | 0 | 101 | 95 |
| IOT_n3 (parent) | 14 | 37 | 0 | 48 | 48 |
| pronoteio-sidecar | 53 | 0 | 0 | 33 | 33 |
| ffp5cs | 3 | 1 | 0 | 12 | 10 (dépôt à archiver) |
| index_olution | 7 | 0 | 0 | 4 | 4 |
| question_diagnostic | 2 | 0 | 0 | 3 | 3 |
| ffp3 | 1 | 0 | 0 | 1 | 1 (dépôt à archiver) |
| desktop-tutorial | 0 | 1 | 0 | 1 | 1 (dépôt à supprimer) |
| projets_code | 0 | 0 | 0 | 1 | 1 |
| audit_bdd, test | 0 | 0 | 0 | 0 | — |

**Cause principale de l'accumulation** : l'option « Automatically delete head branches » est désactivée sur les 10 dépôts actifs. Chaque PR fusionnée laisse donc sa branche derrière elle. Pour l'activer : Settings → General → Pull Requests.

**Total : 714 branches supprimables.** Le script est dans `supprimer_branches_2026-12-08.sh`. 18 branches sont à garder pour l'instant (voir § 4) ; ffp5cs garde `ttt` et `provisoire` en attendant son archivage.

## 2. PR ouvertes (3, toutes dans ForetMap, ouvertes par Dependabot le 2026-12-01)

Les trois échouent au job `quality` (les jobs `test` et `changes` passent).

| PR | Contenu | Cause de l'échec | Avis |
|---|---|---|---|
| #784 | 25 mises à jour mineures ou de correctif | `npm audit` : alerte Socket.IO / Engine.IO (GHSA-v775-f652-7rv6) | Utile. L'alerte ne vient pas de la PR. Mettre à jour socket.io, puis fusionner. |
| #785 | jsdom 30 → 31 (majeure) | 5 tests UI en échec (MapViewMount, usePctAnchorTransform, MarkerModalTabBar, ZoneInfoModalTabBar) | Rupture réelle. À reprendre à la main, ou à fermer en attendant. |
| #786 | @testing-library/jest-dom 7 → 8 (majeure) | 1 test en échec (MusicPlayer) | Petite adaptation à faire. Utile. |

Dependabot signale aussi que le label `dependencies` n'existe pas : il faut le créer, ou le retirer de `dependabot.yml`.

## 3. PR fermées sans fusion : pourquoi, et sont-elles encore utiles ?

### ForetMap (72) : rien n'est perdu
- **Dependabot (≈ 25)** : remplacées par des groupes plus récents ou abandonnées volontairement (express 5, react-dom 19, vite 8… à l'époque). Rien à reprendre.
- **Cursor / Claude (≈ 47)** : chaque PR porte un commentaire de fermeture. Leur contenu a été repris dans des PR d'intégration :
  - v1.57.0 (2026-05-30) ;
  - #177 (v1.60.0) et #186 ;
  - #319, #320, #323 et #328 (v1.100.x, 20–21/08) ;
  - #466, #468, #487, #550 et #561 (septembre).
  - Quelques-unes étaient des doublons (#35, #355, #454, #465, #467).
  - #584 (dossier sûreté) a été fermée à ta demande.
- Seule #18 (« fallback d'affiliation carte élève », mai) n'a pas de commentaire. Elle date d'avant la refonte de mai et sa branche n'existe plus. On peut la considérer comme caduque.

### mood_prod (5) : intégrées
- #178–#183 (découpage de `sidecar_connector`, étapes 4 à 8, PR empilées) : remplacées par **#187** « pile sidecar étapes 3–8 sur main » (PronoteIO 0.26.21), qui a été fusionnée.

### n3_serveur (1) : intégrée
- #53 : redondante avec #51, qui a été fusionnée (commentaire de fermeture explicite).

### IOT_n3 (37) : PR Cursor fermées en masse sans commentaire (30/05, 01/09, 14/11)
Ces PR ne modifiaient que les **pointeurs de sous-modules**. Le code est dans les branches du même nom de `n3_serveur` et `n3_firmwires`, que j'ai vérifiées une par une contre `master`. Résultat : **la plupart ont été reprises à la main, mais 9 correctifs manquent encore**, et ils restent pertinents.

**n3_serveur (master 6.68.0) : correctifs absents**

| Branche | Défaut toujours présent | Priorité |
|---|---|---|
| `cursor/critical-bug-investigation-02f2` | `AuthService::isAuthenticated()` ne relit jamais `n3_users` : un compte désactivé ou rétrogradé garde sa session et son rôle. Repli sur le compte admin de `.env` même quand la table contient des utilisateurs. `UserService::updateUser` écrit en base avant de valider le mot de passe. | **Sécurité, haute** |
| `cursor/critical-bug-investigation-3199` (ex-6.37.1) | Les contrôleurs POST MSP1/N3PP sont construits sans `HmacPolicyService` (`parent::__construct(..., null, null, ...)`) : le mode HMAC strict réglé en supervision ne s'y applique pas. | **Sécurité** |
| `cursor/critical-bug-investigation-9432` (ex-6.37.2) | `CLEAN_MIN_EAU_AQUARIUM` vaut toujours 40 : le nettoyage efface les lectures de trop-plein avant les alertes, et `PumpService` ignore le forçage GPIO 117 (« Forcer OFF »). | **Sûreté hydraulique** |
| `cursor/critical-bug-investigation-6524` (+ `d77d`, `7d96`) | `incrementFeedCounter` incrémente selon l'`id` seul, alors qu'un couple id/gpio incohérent touche une autre sortie. Le toggle accepte 108/109 et peut écraser le compteur. | Moyenne. Reprendre 6524, la plus complète. |
| `cursor/critical-bug-investigation-9618` | `WaterBalanceService::computeReserveStats` / `computeAquariumConsumption` inversent la sémantique « distance » : consommation et remplissage sont permutés. Le même fichier fait le bon calcul ailleurs. | Moyenne |

Intégrées (souvent sous un autre commit) : les correctifs OTA trigger (5.0.304, 5.1.3), POST FFP3 atomique, contrat HMAC (5.1.3), 6.37.3 et 6.37.4 (repris en 6.39.1), 6.53.1 (repris en 6.61.1). `dev-sqlite-fallback` : simple commodité de développement, pas un défaut.

**n3_firmwires : correctifs absents**

| Branche | Défaut toujours présent | Priorité |
|---|---|---|
| `cursor/critical-bug-investigation-ec6c` (même point dans a567, 7f7e, 1f32) | `uploadphotosserver/src/camera_sync.cpp:442` : un scan SD vide recale le curseur NVS. Un seul échec d'ouverture de la carte suffit à oublier définitivement le backlog photo. | **Haute (perte de données)** |
| `cursor/critical-bug-investigation-a937` | ffp5cs : (1) `computeDiffMaree` est appelé sans garde « niveau connu » dans `automatism_sleep.cpp:275`, ce qui peut produire une fausse marée et une mise en veille ; (2) le vidage de file en OTA exclusif jette des POST sans les sauvegarder (`app_tasks_net.cpp:158`) ; (3) la reconnexion WiFi est bloquée pendant la fenêtre de réveil (choix fait en 14.01, à arbitrer). | Moyenne à haute |
| `cursor/critical-bug-investigation-417a` | `automatism_sync.cpp:272` envoie `diffMaree=0` quand le niveau est inconnu, au lieu d'omettre la clé : la base stocke 0 au lieu de NULL. | Basse |
| `cursor/critical-bug-investigation-02f2` | poissonglouton : `nextEventId` n'est persisté que tous les 4 événements. Après un reset, des identifiants sont réutilisés et le serveur (`INSERT IGNORE`) perd des bouteilles sans erreur. | Moyenne |
| (a567, point mineur) | Pas de durée totale maximale sur le téléchargement OTA (`n3_common/src/n3_ota.cpp`). | Basse |

Intégrées : nourrissage (13.92, 14.02, 15.0), file SD (13.83), garde-fou HTTPS, fallback niveaux, chemin OTA des workflows, Phase 3 chauffage/flood/pompe (15.30, 15.36), JPEG 2.81, et les 3 branches Claude de juin (commits 7e04c22, 0c27587, 8784fca).

### Divers
- ffp5cs #1 et desktop-tutorial #1 : brouillons de 2025, sans objet.

## 4. Branches à garder pour l'instant (18)

| Dépôt | Branche | Raison |
|---|---|---|
| ForetMap | `dist-artifact/main` | Branche d'artefacts de build (déploiement), sans historique commun avec main. Ne pas toucher. |
| ForetMap | 3 × `dependabot/...` | PR ouvertes (§ 2). |
| ForetMap | `claude/gl-decisions-integration` | Commit postérieur à la fusion : `docs/prompts/gl-decisions/RAPPORT_FINAL.md` (212 lignes) **absent de main**. À rapatrier, puis supprimer. |
| mood_prod | `claude/gallant-turing-lu9vxj` | `docs/olutionsuivi/lots/N12.md` **absent de main**. À rapatrier, puis supprimer. |
| mood_prod | `suivi03/N1-reglages` | Résultat de la suite de tests (1 317 tests OK) : main contient encore le gabarit `RESULTAT_MCP`. Correctif d'une ligne, puis supprimer. |
| mood_prod | `prompts/porte-entree-complete` | 9 prompts (série « porte d'entrée complète », 17/11) jamais versés dans main. À décider : rapatrier ou abandonner. |
| n3_serveur | 02f2, 3199, 9432, 6524, d77d, 9618 | Correctifs manquants (§ 3). |
| n3_firmwires | ec6c, a937, 417a, 02f2 | Correctifs manquants (§ 3). |

## 5. Branches supprimables (714) : détail des catégories
1. **Déjà fusionnées** (aucun commit absent de la branche par défaut) : 565.
2. **PR fusionnée en squash** : 83. J'ai vérifié que les commits ajoutés après la fusion sont bien dans la branche par défaut (contrôle du contenu, par exemple ffp5cs 14.02, `composer` platform PHP 8.1, `restore()` olutionmcp, cpanel-update via la PR #25 du sidecar, `lockSession` du plan ForetMap).
3. **IOT_n3, 29 branches Cursor** : elles ne contiennent que des bumps de pointeurs de sous-modules. Le code vit dans n3_serveur / n3_firmwires.
4. **Branches Cursor intégrées** de n3_serveur (16) et n3_firmwires (16) : voir § 3.
5. **Sans PR, caduques** :
   - ForetMap `claude/gl-ensemble-unifie-donnees` : les données ont été livrées par les migrations 356–362 ;
   - ForetMap `claude/gl-sim-contenu-prod` : instantané déjà dans `data/gl/sim/` ;
   - mood_prod `transfert/sidecar-robustesse-2026-11` : P9–P12 et 0.9.0 sont dans pronoteio-sidecar ;
   - projets_code `claude/bug-analysis-monitoring-toe36c` : rapport d'audit de juin, dépassé ;
   - desktop-tutorial `ffp3cs_test`.

## 6. Dépôts entiers
- **ffp5cs** (privé, inactif depuis le 2026-03-06) : le firmware vit désormais dans `n3_firmwires/ffp5cs` (v15.36). Les branches `ttt` et `provisoire` sont des divergences de 2025. → **Archiver le dépôt.**
- **ffp3** (public, inactif depuis le 2026-03-20) : semble remplacé par n3_serveur. → Archiver. ⚠️ **Un fichier `.env` (1,4 Ko, modifié en février 2026 avec un message « configuration authentification ») est versionné dans ce dépôt public.** Je n'ai pas lu son contenu. Si les identifiants qu'il contient sont encore en service, il faut les changer, puis retirer le fichier de l'historique ou rendre le dépôt privé. `error_log` et `cronlog.txt` sont aussi versionnés.
- **test**, **desktop-tutorial** : vides (README seul). → À supprimer.
- **audit_bdd** : un seul commit d'initialisation (30/10). À garder si le projet est prévu.

## 7. Suites données le 2026-12-08 (après-midi)

- **Suppression des branches et archivage** : impossibles depuis la session Claude (le proxy GitHub
  refuse la suppression de références et la modification des réglages d'un dépôt). Le script
  `supprimer_branches_2026-12-08.sh` est à lancer sur ta machine avec `gh` : simulation par défaut,
  `--go` pour appliquer. Il ne supprime une branche que si son dernier commit est encore celui vu
  pendant l'audit, puis archive ffp5cs, ffp3, test et desktop-tutorial.
- **PR Dependabot de ForetMap** : toutes trois jugées utiles et mises à jour. La fusion n'a pas
  pu être faite depuis la session.
  - **#784** : fusion de `main`, et surcharge `overrides.exceljs.unzipper` ^0.12.5 contre l'avis
    élevé GHSA-2756-j7rr-9464, qui rendait l'étape `npm audit` rouge **sur `main` lui-même** depuis
    le 08/12. Lecture Excel vérifiée.
  - **#786** (jest-dom 8) : rebâtie sur la #784. Aucune adaptation nécessaire.
  - **#785** (jsdom 31) : rebâtie sur la #784. Cinq tests UI comparaient la chaîne exacte d'un
    style que jsdom 31 resérialise ; ils comparent désormais la valeur.
  - Ordre de fusion : **#784 d'abord**, puis #786 et #785.
