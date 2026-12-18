# PlayChessBooks (Personal Fork)

Turn a photo of a chess book page or a PDF into an interactive lesson: the diagram becomes a live board, the moves become a navigable tree, and the notes appear at the right moment. Then play the position against Stockfish.

Forked from [ahmadsoliman/PlayChessBooks](https://github.com/ahmadsoliman/PlayChessBooks) (GPL-3.0). Stripped down for personal local use — no accounts, no billing, no cloud deployment.

**What's kept:** OCR/PDF import pipeline, Study/Explore/Play modes, board editor, browser library (IndexedDB), content pages (famous games, openings, classic books, quiz), Stockfish play.

**What's removed/disabled:** Supabase auth, Paddle billing, Cloudflare/Cloud Run deployment, Turnstile CAPTCHA, legal pages.

## Quick start

```sh
cp .env.example .env
cp .env.example backend/.env
cp frontend/.env.example frontend/.env
```

With Docker:
```sh
docker compose up --build
# frontend: http://localhost:5173  API: http://localhost:8000/api/v1/health
```

Without Docker:
```sh
cd backend && uv sync && uv run uvicorn app.main:app --reload
cd frontend && npm install && npm run dev
docker compose up ocr   # the local text reader, on http://localhost:8080
```

`make check` runs every linter and test.

## Self-hosting

**Hardware:** 4 vCPU and 8 GB RAM, no GPU. A page takes up to about a minute with the local models.

```sh
git clone https://github.com/ahmadsoliman/PlayChessBooks && cd PlayChessBooks
cp .env.example .env            # set DOMAIN for HTTPS; see the comments in the file
docker compose -f docker-compose.prod.yml build
# Board model (chessimg2pos, MIT, a 125 MB download checked against its SHA-256):
docker compose -f docker-compose.prod.yml run --rm --no-deps --user root backend python -m scripts.fetch_models
docker compose -f docker-compose.prod.yml up -d
```

- **Web:** Caddy serves the app, proxies `/api` and gets HTTPS certificates when `DOMAIN` is a real host name.
- **OCR:** the `ocr` service runs a small OCR vision model with llama.cpp; the first start downloads it (`OCR_HF_MODEL`).
- **Gemini:** optional. With `GEMINI_API_KEY` set and `LLM_FALLBACK=gemini`, a page whose text can't be read (the main reader fails, or some moves can't be played) is read again with Gemini, and when neither reading is clean the two are combined move by move, keeping whichever version of each move python-chess can play. Use a paid API key. Set `LLM_FALLBACK=none` to never send images to Google. `GEMINI_DAILY_CAP` limits calls per day for the instance, `GEMINI_DAILY_CAP_PER_IP` (default 100) for each client.
- **A public instance:** one CPU server reads about one page a minute with the local OCR model, which is fine for a few users but not for a public site. Set `TEXT_READER=gemini` to read pages with Gemini Flash-Lite in a few seconds for a fraction of a cent each, and leave `COMPOSE_PROFILES` empty so the OCR model isn't started. PDFs with their own text layer skip the text reader either way. Say in your privacy policy that page images go to Google.
- **LlamaParse:** `TEXT_READER=llamaparse` reads pages with LlamaParse (LlamaIndex Cloud) using `LLAMA_CLOUD_API_KEY`; `LLAMAPARSE_TIER` (default `agentic`, 10 credits a page) and `LLAMAPARSE_DAILY_CAP` set cost and limits. Page images go to LlamaIndex; each job is deleted there once read.
- **Paid-read limits with accounts:** signed-in users' LlamaParse and Gemini reads are counted in Supabase (`public.take_paid_read`), so the daily limits survive restarts. The numbers are in the `private.limits` table (40 reads per account, 300 LlamaParse pages and 2000 Gemini calls for the whole app, per UTC day); change them with an `update`. `PAID_READ_BUDGET=memory` counts in memory instead (`GEMINI_DAILY_CAP_PER_IP`).
- **Hosted (Cloudflare Pages + Cloud Run):** no server to run; free tiers cover a small private instance. Every step is in [docs/deploy.md](docs/deploy.md).
- **Monitoring:** set `METRICS_TOKEN` and scrape `GET /api/v1/metrics` with `Authorization: Bearer <token>` (Prometheus text): reads by text source, reading notes per lesson, seconds per step, error codes, how the W/B marker was read. Each read is also logged as one JSON line (`docker compose logs backend`). No images, text or IP addresses are recorded.
- **Limits:** `RATE_LIMIT_PER_IP` (lessons read, default 20 per hour), `BOARD_RATE_LIMIT_PER_IP` (board checks before a lesson is read, default 60 per hour), `REGIONS_RATE_LIMIT_PER_IP` (finding lessons on PDF book pages, default 600 pages per hour), `MAX_UPLOAD_MB`, `JOB_TIMEOUT_S`.
- **Privacy:** uploads live in a RAM-only `tmpfs` and are deleted as soon as a page is read. A PDF book stays in the browser unless the user keeps it in their account (Supabase Storage); the server only gets page images to find lessons and the crop of the lesson being read. Lessons, books and kept PDFs are stored in each user's Supabase account, readable only by them, and users can delete their account from `/account`. LlamaParse jobs are deleted once read. The app's `/privacy` and `/terms` pages describe the hosted setup in docs/deploy.md: edit `frontend/src/components/LegalScreen.tsx` if yours differs, and set `VITE_CONTACT_EMAIL` so people can reach you.
- **Benchmarks:** `backend/scripts/bench_pages.py` measures the whole reading (board, side to move, main line, whole tree, seconds per page) on your own pages; `bench_board.py` and `bench_text.py` measure one model each. See `docs/benchmarks/`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributors sign a [CLA](CLA.md) on their first pull request.

## License

PlayChessBooks is licensed under the [GNU General Public License v3.0 or later](LICENSE).

Third-party components:
- [chessground](https://github.com/lichess-org/chessground) (GPL-3.0) for the board.
- [python-chess](https://github.com/niklasf/python-chess) (GPL-3.0) for chess rules on the server.
- [pillow-heif](https://github.com/bigcat88/pillow_heif) (BSD-3-Clause; its wheels bundle libheif and libde265, LGPL-3.0, and x265, GPL-2.0+) to read iPhone HEIC photos on the server.
- [PDF.js](https://github.com/mozilla/pdf.js) (`pdfjs-dist`, Apache-2.0) to show PDF books in the browser.
- [Stockfish](https://stockfishchess.org/) via [stockfish.js](https://github.com/nmrugg/stockfish.js) (GPL-3.0), added in milestone M2.
- [chessimg2pos](https://github.com/mdicio/chessimg2pos) board recognition model by Marco Dicio (MIT). It is downloaded by `backend/scripts/fetch_models.py`, not stored in this repository.
