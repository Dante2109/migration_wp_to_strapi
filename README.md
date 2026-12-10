# WordPress → Strapi Migration

Node.js scripts that migrate blog **posts and pages from WordPress (WPGraphQL) into Strapi**, keeping content, SEO and Open Graph metadata, authors, categories and tags. The repo also includes the target Strapi project and a Stellate edge-caching config.

> Built while working on the IRCTC eCatering blog at Ipsator.

## What's inside

```
migration/                         Migration scripts
├── posts.js                       WordPress posts → Strapi posts
├── pages.js                       WordPress pages → Strapi pages
├── services/
│   ├── gettingWordpressData.js    Reads posts/pages via WPGraphQL
│   └── gettingStrapiData.js       Reads existing Strapi entries (to skip duplicates)
└── constants.js
backend/my-strapi-project/         Strapi CMS with `post` and `page` content types
                                   (author, avatar, featured-image, SEO, Open Graph components)
stellate/stellate.ts               Stellate config: caches all GraphQL queries (maxAge 900s, SWR 900s)
assets/                            Blog images
```

## How it works

1. Fetch posts/pages from the WordPress GraphQL endpoint (`posts`, `pages` with title, content, excerpt, slug, date, featured image, SEO/Open Graph fields, author, categories, tags).
2. Map each WordPress node to the Strapi `post` / `page` content type, including SEO title, canonical URL, meta description and Open Graph data.
3. Create or update the entries in Strapi with GraphQL mutations (`createPost` / `updatePost`), authenticated with a Strapi API token.
4. Optionally put Stellate in front of Strapi's GraphQL API as an edge cache.

## Setup

```bash
cd migration
npm install
# create migration/.env with:
#   STRAPI_AUTH_TOKEN=<your Strapi API token>
node posts.js
node pages.js
```

```bash
cd backend/my-strapi-project
npm install
cp .env.example .env
npm run develop
```
