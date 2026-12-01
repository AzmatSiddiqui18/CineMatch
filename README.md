# CineMatch — Content-Based Movie Recommendation System

CineMatch combines an offline Python recommendation pipeline with a Next.js application. It uses movie metadata to build content profiles, calculates similarity with TF-IDF and cosine similarity, and serves precomputed recommendations through a lightweight JSON artifact.

The key design decision is to move model computation out of the request path: recommendation generation happens offline, while the web application performs fast lookups when a user opens a movie.

## Product screenshots

### Search and discovery
![CineMatch home page](./screenshots/homepage.png)

### Movie details and recommendations
![Movie details](./screenshots/movie_details.png)

### Model analysis
![Model analysis](./screenshots/model_analysis.png)

## How recommendations are generated

1. **Data collection:** Python ingestion scripts collect movie metadata from TMDB.
2. **Feature engineering:** overview, genres, keywords, top cast members and director information are combined into a document per movie. Genres and director features are weighted more heavily.
3. **Token normalization:** multi-word names and terms are normalized to reduce accidental partial-name matches.
4. **TF-IDF:** the text corpus is transformed into sparse numerical feature vectors.
5. **Cosine similarity:** pairwise similarity is computed and the top 10 matches per movie are selected.
6. **Artifact generation:** recommendation IDs/scores and model run statistics are serialized to JSON.
7. **Web delivery:** Next.js fetches movie metadata from Supabase and resolves the precomputed recommendation IDs.

## Architecture

```text
TMDB API
   |
   v
Python ingestion (ml/collect_data.py)
   |
   v
Clean movie dataset
   |
   v
Feature engineering + TF-IDF
   |
   v
Cosine similarity matrix
   |
   v
Top-10 recommendations JSON
   |
   +------------------+
   |                  |
   v                  v
Next.js app       Supabase movie metadata
   |                  |
   +--------+---------+
            |
            v
Movie details + ranked recommendations
```

## Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 14, React, TypeScript |
| Styling | Tailwind CSS, CSS |
| Data | Supabase PostgreSQL |
| ML pipeline | Python, Pandas, NumPy, scikit-learn |
| Recommendation method | TF-IDF, cosine similarity |
| Source metadata | TMDB API |
| Deployment target | Vercel |

## Run locally

### 1. Configure the database

Create a Supabase project and run `supabase/schema.sql` in the SQL Editor.

### 2. Configure environment variables

Create `.env.local` in the repository root:

```env
TMDB_API_READ_ACCESS_TOKEN=your_tmdb_read_access_token
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY=YOUR_SERVER_OR_OFFLINE_ONLY_KEY
```

The service-role key is only for trusted offline ingestion. Never expose it to browser code or commit it.

### 3. Run the ML pipeline

```bash
cd ml
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
python collect_data.py --limit 150
python train.py
python load_supabase.py
```

### 4. Run the web application

```bash
cd ..
npm install
npm run dev
```

Open `http://localhost:3000`.

## Repository map

```text
ml/
├── collect_data.py       # TMDB ingestion
├── train.py              # Feature engineering and similarity generation
├── load_supabase.py      # Database loading
└── requirements.txt

src/
├── app/                  # Next.js routes
├── components/           # Search, navigation, movie cards
├── data/
│   ├── recommendations.json
│   └── model_stats.json
└── lib/                  # Supabase client

screenshots/              # Committed UI captures
supabase/schema.sql       # Database schema
```

## Engineering trade-offs

- **Offline compute:** avoids recomputing a similarity matrix for every page request.
- **Precomputed artifact:** makes serving recommendations simple, but the artifact must be regenerated when the dataset or feature strategy changes.
- **Content-based approach:** can recommend items with similar metadata without relying on collaborative user ratings, but inherits metadata quality and coverage limitations.
- **Explainability:** similarity scores can be inspected alongside the feature construction process, though they are not probabilities that a user will like a film.

## Attribution

Movie metadata and images are provided by [The Movie Database (TMDB)](https://www.themoviedb.org/). This project is not endorsed or certified by TMDB.
