# Supabase : Setup & connexion client

## Projets

| Env      | Project ref                             | Usage                                 | URL                                  |
| -------- | --------------------------------------- | ------------------------------------- | ------------------------------------ |
| **dev**  | `naturegraph-dev` (`<ID_PROJET_DEV>`)   | local + branche `develop` + `staging` | https://<ID_PROJET_DEV>.supabase.co  |
| **prod** | `naturegraph-prod` (`<ID_PROJET_PROD>`) | branche `main` uniquement             | https://<ID_PROJET_PROD>.supabase.co |

> Deux projets séparés : le développement local, `develop` et `staging` (beta) utilisent
> uniquement la base **dev**. Seule la branche `main` (production) parle à la base **prod**.
> Détail : `docs/devops/environments.md`.
>
> Les vrais identifiants (`<ID_PROJET_DEV>`, `<ID_PROJET_PROD>`) figurent dans le tableau
> en tête de `docs/devops/environments.md` (section « MISE A JOUR 2026-08-19 : dev et prod
> sont 2 BASES SEPAREES »).

## Variables d'environnement

```ini
# .env.local (jamais commité) : toujours la base DEV en local
VITE_SUPABASE_URL=https://<ID_PROJET_DEV>.supabase.co
VITE_SUPABASE_ANON_KEY=sb_publishable_xxx   # publishable key (anon)
```

**Règles** :

- Préfixe `VITE_` obligatoire (sinon Vite ne l'expose pas au client).
- **Jamais** de `service_role` côté client. Ces clés vivent uniquement dans les Edge Functions et les jobs serveur.
- Le frontend ne doit jamais bypasser RLS. Toute la sécurité repose dessus.

## Client TypeScript

`src/lib/supabase.ts` :

```ts
import { createClient } from '@supabase/supabase-js'
import type { Database } from '@/types/supabase' // généré par supabase gen types

const url = import.meta.env.VITE_SUPABASE_URL
const anonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const isSupabaseConfigured = Boolean(url && anonKey)

export const supabase = isSupabaseConfigured
  ? createClient<Database>(url, anonKey, {
      auth: {
        persistSession: true,
        autoRefreshToken: true,
        detectSessionInUrl: true,
        storageKey: 'naturegraph-auth',
      },
      global: { headers: { 'x-application-name': 'naturegraph-web' } },
    })
  : null
```

**Pourquoi le `null` fallback** : Le projet supporte un **mode démo** sans backend (mocks). Les hooks (`useFeed`, `useProfile`...) court-circuitent les requêtes quand `isSupabaseConfigured === false`. Cela permet de :

- Faire tourner le front sans creds (onboarding contributeurs / preview Vercel public).
- Garder les Storybook / snapshots déterministes.

## Génération des types

```bash
# Lecture seule du schéma. <ID_PROJET_PROD> = base PROD, référence par défaut du
# contrôle de dérive (scripts/check-supabase-types-drift.mjs, SUPABASE_PROJECT_ID).
npx supabase gen types typescript \
  --project-id <ID_PROJET_PROD> \
  > src/types/supabase.ts
```

À refaire **après chaque migration de schéma**. La CI vérifiera (cf. `devops/deployment.md`) que `git diff` sur ce fichier est vide après regénération.

## Connexion vérifiée

Smoke test inclus dans `docs/api-connection/endpoints.md` (section « Smoke test »).

## MCP server (dev workflow)

Un serveur MCP Supabase est configuré dans `.mcp.json` pour permettre à Claude d'appliquer migrations / lire logs / générer types directement. Scope : `project`. Voir `.mcp.json`.
