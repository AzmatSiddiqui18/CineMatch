<div align="center">

<img src="./assets/cinematch-banner.svg" alt="CineMatch project banner" width="100%"/>

[![Live Demo](https://img.shields.io/badge/Production_Deployment-Open-7c3aed?style=for-the-badge&logo=vercel)](https://cine-match-olive.vercel.app)

</div>
> **Access note:** this production deployment currently uses Vercel team SSO protection. Visitors outside the team may be asked to sign in.


<div align="center">

# CineMatch

**Content-based movie recommendations, computed offline and served fast.**

[![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/) [![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://python.org/) [![scikit--learn](https://img.shields.io/badge/scikit--learn-TF--IDF-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/) [![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/)

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,python,supabase,tailwind" alt="Next.js, React, TypeScript, Python, Supabase and Tailwind" />

</div>

## Screenshots

| Current local build | Movie details | Model analysis |
|---|---|---|
| ![Local homepage](./screenshots/homepage-local.png) | ![Movie details](./screenshots/movie_details.png) | ![Model analysis](./screenshots/model_analysis.png) |

## Recommendation pipeline

1. Collect movie metadata from TMDB.
2. Combine overview, genres, keywords, cast and director features.
3. Build TF-IDF vectors and calculate cosine similarity.
4. Save top-10 recommendations per movie as JSON.
5. Resolve recommendation IDs in the Next.js app using Supabase metadata.

~~~text
TMDB -> Python feature pipeline -> TF-IDF -> cosine similarity
                                      |
                                      v
                             top-10 JSON artifact
                                      |
                                      v
                         Next.js + Supabase frontend
~~~

## Stack

- **Frontend:** Next.js 14, React, TypeScript, Tailwind CSS
- **Data:** Supabase PostgreSQL
- **ML:** Python, Pandas, NumPy, scikit-learn
- **Recommendation:** TF-IDF + cosine similarity

## Run locally

**Requirements:** Node.js 18+, Python, npm, Supabase project, TMDB API token.

Create the database using **supabase/schema.sql**, then configure **.env.local**:

~~~env
TMDB_API_READ_ACCESS_TOKEN=YOUR_TMDB_TOKEN
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY=SERVER_OR_OFFLINE_ONLY
~~~

~~~bash
npm install
npm run dev
~~~

Open http://localhost:3000.

## Rebuild recommendation data

~~~bash
cd ml
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python collect_data.py --limit 150
python train.py
python load_supabase.py
~~~

## Deploy

The Next.js application is compatible with Vercel. Configure the NEXT_PUBLIC variables in Vercel. Keep SUPABASE_SERVICE_ROLE_KEY server-side or offline-only; never expose it to browser code.

## Repository layout

~~~text
ml/                 # TMDB ingestion, feature engineering and model build
src/app/            # Next.js routes
src/components/     # Search, navigation and movie cards
src/data/           # Precomputed recommendation artifacts
src/lib/            # Supabase client
screenshots/        # UI captures
supabase/schema.sql # Database schema
~~~

**Attribution:** movie metadata and images are provided by [TMDB](https://www.themoviedb.org/). This project is not endorsed or certified by TMDB.
