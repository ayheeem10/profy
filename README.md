# Profy — La marketplace tunisienne des cours particuliers

> "Trouve le professeur qui te correspond."

Ce dépôt contient les **fondations** de Profy : design system, homepage,
recherche de professeurs, authentification par rôle (élève / professeur /
admin), et une base de données PostgreSQL complète sur Supabase.

## Stack

- **Next.js 16** (App Router, Turbopack) + **TypeScript** + **Tailwind CSS v4**
- **NextAuth v5** (Credentials, sessions JWT, protection de routes par rôle)
- **Supabase** (PostgreSQL + client JS officiel — pas d'ORM, pas de CLI de migration)
- **React Hook Form** + **Zod** pour les formulaires

## Démarrer en local

### 1. Crée un projet Supabase

Sur [supabase.com](https://supabase.com) → New Project (gratuit).

### 2. Crée les tables (une seule fois)

Dans Supabase → **SQL Editor** :
1. Ouvre `supabase/schema.sql` de ce projet, copie tout le contenu, colle-le dans l'éditeur SQL, clique **Run**.
2. Fais pareil avec `supabase/seed.sql` (données de démo : villes, matières, 5 professeurs fictifs).

C'est tout — pas de CLI, pas de migration, pas de génération de client.

### 3. Récupère tes clés API

Dans Supabase → **Project Settings → API** :
- **Project URL** → sera `NEXT_PUBLIC_SUPABASE_URL`
- **service_role key** (⚠️ secrète, jamais exposée au navigateur) → sera `SUPABASE_SERVICE_ROLE_KEY`

### 4. Configure et lance le projet

```bash
npm install
cp .env.example .env
```

Renseigne dans `.env` :
- `NEXT_PUBLIC_SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `AUTH_SECRET` (génère avec `npx auth secret`)

```bash
npm run dev
```

L'app tourne sur `http://localhost:3000`. Teste `/register`, `/become-teacher`,
puis connecte-toi sur `/login`. Les comptes de démo (voir `supabase/seed.sql`)
utilisent tous le mot de passe `Profy2026!`.

## Déployer sur Netlify

1. Pousse le projet sur GitHub.
2. Netlify → **Add new site → Import from Git** → sélectionne le repo (Netlify détecte Next.js automatiquement).
3. **Site configuration → Environment variables**, ajoute les 3 mêmes variables que dans `.env` (avec `AUTH_URL` pointant vers ton domaine Netlify, ex: `https://profy.netlify.app`).
4. Déploie.

Comme les tables sont déjà créées dans Supabase (étape 2), il n'y a rien
d'autre à faire — le site Netlify se connecte directement à la même base.

## Ce qui est construit (fondations)

- [x] Design system (tokens, composants UI réutilisables)
- [x] Homepage complète et responsive (hero, recherche, matières, "comment ça marche", profs populaires, CTA)
- [x] Authentification (inscription élève, inscription professeur, connexion, déconnexion, sessions JWT) — branchée sur Supabase
- [x] Protection des routes par rôle (`/dashboard`, `/teacher/dashboard`, `/admin`)
- [x] Recherche de professeurs avec filtres réels (`/teachers`, `/teachers/[ville]`, `/subjects`, `/subjects/[matiere]`, `/teacher/[id]`) — sur données de démonstration statiques pour l'instant
- [x] Base de données PostgreSQL complète (16+ tables, relations, index anti-double-réservation)

## Prochaines étapes (non incluses dans cette itération)

Calendrier de disponibilités, réservation, messagerie, avis, paiements
(D17/Flouci/IZI), dashboard admin complet, notifications, SEO avancé.

## Structure du projet

```
src/
  app/                  routes (App Router)
  components/
    ui/                 composants de base (Button, Card, Input, Modal...)
    layout/              Navbar, Footer
    home/                sections de la homepage
    auth/                formulaires d'authentification
    dashboard/           coquille des dashboards protégés
    teachers/             carte + recherche de professeurs
  lib/
    supabase.ts          client Supabase (utilisé partout côté serveur)
    validations.ts       schémas Zod partagés
    demo-data.ts          données fictives pour la recherche/homepage
  auth.ts / auth.config.ts   configuration NextAuth (edge-safe + complète)
  proxy.ts               protection de routes par rôle (ex-middleware)
supabase/
  schema.sql             toutes les tables (à coller une fois dans SQL Editor)
  seed.sql                données de démonstration
```
