# Rollback d'urgence : revenir à la prod stable après une release

> Pour les cas « on a releasé, ça bug pour les vrais users, il faut revenir MAINTENANT ».
> Objectif : rétablir l'état stable en **quelques minutes**, sans paniquer.

## 0. Point de retour connu-bon (AVANT la prochaine MAJ)

**Prod stable actuelle = V0.8.2** :

- **Git** : `origin/main` = `01286ac` (« Release V0.8.2 », 2026-08-12).
- **Vercel** : le déploiement Production actif correspondant (Vercel garde l'historique).
- **DB Supabase PROD** : `hrxgduvworofnrjmgpcj` (backups auto quotidiens + PITR sur le plan Pro).

### À FAIRE juste avant de merger la release (pré-release)

1. **Taguer la prod stable** (filet git) :
   ```bash
   git fetch origin
   git tag prod-stable-v0.8.2 origin/main   # 01286ac
   git push origin prod-stable-v0.8.2
   ```
2. **Noter l'ID du déploiement Vercel Production actif** (Vercel → projet → Deployments →
   le déploiement marqué « Production »). C'est la cible du rollback instantané.
3. (Optionnel, ceinture+bretelles) Vérifier dans Supabase que le **PITR** est actif et
   noter l'heure du merge (pour pouvoir restaurer la DB à « juste avant » si besoin).

## 1. Rollback CODE, le plus rapide (recommandé) : Vercel Instant Rollback

C'est le levier le plus sûr et quasi instantané. **Ne touche pas la DB.**

1. Vercel → projet Naturegraph → onglet **Deployments**.
2. Repérer le **dernier déploiement Production stable** (le V0.8.2 noté en §0.2, ou tout
   déploiement antérieur à la release fautive).
3. Menu `⋯` → **Promote to Production** (ou « Instant Rollback »).
4. En ~30 s, `naturegraph.ca` re-sert l'ancien build. Vérifier le site + Sentry.

> Pourquoi c'est sûr tant que les migrations de la release sont **additives**
> (ajout de colonnes, `CREATE OR REPLACE` de fonctions compatibles) : l'ancien code
> **ignore** les nouvelles colonnes, il tourne donc sans problème sur la DB « migrée ».
> **Pas besoin de toucher la DB** pour un rollback de code. Sinon, voir §3.

## 2. Rollback CODE via git (si on préfère repartir de main)

Les releases arrivent sur `main` en **squash-merge** (1 commit « Release vX.Y.Z (#PR) »,
cf. skill `release-prod`). Ce commit n'a qu'un parent : on le revert **sans** `-m 1`
(l'option `-m` est réservée aux commits de merge et ferait échouer la commande ici).

```bash
git fetch origin
# Option A (propre) : revert du commit de release (squash) sur main
git checkout main && git pull origin main
git log --oneline -5 origin/main          # repérer le SHA « Release vX.Y.Z (#PR) »
git revert <SHA_du_commit_de_release>
git push origin main            # Vercel redeploie l'ancien etat
# Option B (radical, à éviter sauf nécessité) : forcer main sur la prod stable
# git reset --hard prod-stable-v0.8.2 && git push --force-with-lease origin main
```

Vercel redéploie automatiquement sur push `main`. Un peu plus lent que l'Instant Rollback
mais laisse un historique git propre (Option A).

## 3. Rollback DB : à évaluer release par release

Avant de toucher la DB, regarder les migrations embarquées par la release fautive :

```bash
git diff --name-only <SHA_du_commit_de_release>~1 <SHA_du_commit_de_release> -- supabase/migrations/
```

**Cas courant : aucune migration, ou migrations additives et idempotentes** (ajout de
colonnes, de tables, d'index, `CREATE OR REPLACE` de fonctions compatibles). La règle 6 du
skill `release-prod` impose ce format. **Un rollback de code (§1 ou §2) suffit.** On **NE
défait PAS** la migration : ce qu'elle a ajouté reste en base, inoffensif pour l'ancien code.

**Cas rare : migration destructive** (DROP colonne/table, changement de type, backfill de
données) et l'ancien code ne tourne plus sur la DB migrée, ou des données sont à restaurer :

- Supabase Pro → **Point-in-Time Recovery** : restaurer la DB à un timestamp **juste avant**
  le merge (d'où l'intérêt de noter l'heure en §0.3). Procédure détaillée : `RESTAURATION_BACKUP.md`.
- ⚠️ PITR restaure TOUTE la base à cet instant : on **perd** les écritures users faites depuis
  (posts, réactions…). À ne faire qu'en dernier recours, en connaissance de cause.

## 4. Après un rollback

- [ ] Vérifier `naturegraph.ca` (200, feed, login) + **Sentry** calme.
- [ ] Communiquer si besoin (notif in-app / statut).
- [ ] `git`: remettre `develop`/`staging` cohérents avec ce qui est réellement en prod.
- [ ] Post-mortem : quel bug ? reproduire en **dev** (base DEV), corriger, re-tester, re-release.

## Règle d'or

**On garde toujours un déploiement Production stable identifié dans Vercel** (§0.2) : c'est
le rollback le plus rapide et le plus sûr. Le git tag `prod-stable-*` en est le double.
