# Handoff: DocCite — Minimalist Hybrid RAG & Automated Eval Engine

> **Tanggal handoff:** 23 Desember 2026
> **Tujuan:** Dokumen ini digunakan untuk melanjutkan pengerjaan proyek **DocCite** di `agy` CLI tanpa kehilangan konteks.

---

## 1. Konteks & Tujuan Proyek

- **Proyek:** **DocCite — Minimalist Hybrid RAG & Automated Eval Engine** (mengacu penuh pada `prd_doccite_manual.md`).
- **Tujuan utama:** User (**Nico**) mengerjakan proyek ini secara **100% manual** (dengan bimbingan, penjelasan, dan review dari AI—bukan auto-generate seluruh kode) sebagai persiapan **magang mulai 4 Januari 2027** (sisa waktu ~12 hari).
- **Inti produk (v1):** REST API + Automated Eval CLI yang menerima dokumen `.md`/`.txt`, memecahnya menjadi *chunks*, mengindeksnya di PostgreSQL dengan **Hybrid Search** (`pgvector` + `tsvector` + RRF), menjawab pertanyaan dengan **wajib sitasi**, menolak menjawab jika informasi tidak ada di dokumen (*closed-world refusal* + anti *prompt injection*), dan punya **Eval Runner otomatis** (`>= 25` kasus uji).
- **Non-goals v1 (hindari scope creep):** tanpa login/OAuth/RBAC, tanpa UI frontend kompleks, tanpa OCR PDF scan, fokus *single-turn Q&A*, dan tanpa framework AI berat (LangChain, LlamaIndex, Mastra).

---

## 2. Keputusan yang Sudah Dikunci

| Aspek | Keputusan |
|---|---|
| **Bahasa & Package Manager** | Python 3.11+ dikelola dengan `uv` |
| **Web API & Validasi** | FastAPI + Uvicorn + Pydantic v2 (`pydantic-settings`) |
| **Database** | PostgreSQL (`pgvector/pgvector:pg16` via Docker Compose) + `psycopg` (SQL mentah agar query `pgvector` dan `tsvector` benar-benar dipahami) |
| **Testing** | `pytest` |
| **Metodologi RPL (SDLC)** | **Hybrid: Incremental + V-Model Lite** — Fase 0 Desain Sistem dulu (upfront blueprint), lalu 4 Inkremen sesuai 4 Milestone di `prd_doccite_manual.md`. Setiap inkremen wajib lulus pengujian sebelum lanjut ke inkremen berikutnya. |
| **Target Metrik Eval (v1)** | `Recall@5 >= 85%`, `Citation Validity = 100%`, `Refusal Accuracy >= 90%`, plus `Latency P50/P95` dan token usage |

### Tools Lokal yang Sudah Terverifikasi
- Python `3.11.7` (`C:\Users\Pongo\AppData\Local\Programs\Python\Python311\python.exe`)
- `uv 0.13.9` (`C:\Users\Pongo\.local\bin\uv.exe`)
- Docker `29.7.2`
- Git `2.47.0`

---

## 3. Status Workspace Saat Ini (`D:\Dev\AI Engineer\DocCite`)

### Sudah Selesai
- `uv init --no-readme` sudah dijalankan.
- `uv add fastapi uvicorn pydantic-settings` sudah berhasil dijalankan.
- Versi dependency yang terpasang di `pyproject.toml`:
  - `fastapi>=0.168.4`
  - `pydantic-settings>=2.16.4`
  - `uvicorn>=0.58.0`
- Daftar file/folder yang ada saat ini:
  - `prd_doccite_manual.md`
  - `pyproject.toml`
  - `uv.lock`
  - `.python-version`
  - `.venv/`
  - `src/`

### Belum Dilakukan
- `git init` dan `.gitignore` (pastikan `.venv/`, `.env`, `__pycache__/` masuk ignore).
- `.env.example`
- `docker-compose.yml` (`pgvector/pgvector:pg16`)
- Blueprint desain `docs/01-system-design.md`

---

## 4. Hal yang Belum Dikunci (Mulai dari Sini)

Sebelum masuk ke penulisan kode, konfirmasikan 2 keputusan ini dengan user:

1. **Pilihan Provider AI & Embedding:**
   - **Gemini API** (`google-genai`) atau **OpenAI API** (`openai`)?
   - Keputusan ini menentukan dimensi kolom `embedding vector(N)` pada tabel `document_chunks` di PostgreSQL.
2. **Preferensi Pembuatan `docs/01-system-design.md`:**
   - Apakah user ingin **dibuatkan langsung** sebagai acuan ngoding manual, atau **dipandu langkah demi langkah** untuk menulisnya sendiri?

---

## 5. Roadmap 12 Hari (23 Des 2026 – 4 Jan 2027)

- **Hari 1 (Fase 0 — Desain Sistem RPL):**
  - Kunci provider AI & embedding.
  - Jalankan `git init` + buat `.gitignore` (dan `.env.example`).
  - Susun `docs/01-system-design.md`: struktur folder `src/doccite/`, skema 3 tabel PostgreSQL (`documents`, `document_chunks`, `query_logs`) + index HNSW & GIN, kontrak 5 endpoint API (`GET /api/health`, `POST /api/documents`, `GET /api/documents`, `DELETE /api/documents/:id`, `POST /api/ask`), rencana pengujian V-Model, serta tema 3–5 file `.md` korpus uji.
- **Hari 2–4 (Milestone 1 — Fondasi DB & Ingestion Pipeline):**
  - Setup `docker-compose.yml` (`pgvector/pgvector:pg16`), migrasi SQL 3 tabel + index HNSW & GIN.
  - Implementasi manual chunker (600–800 karakter, overlap 100–120 karakter, potong di batas paragraf/kalimat) + unit test.
  - Implementasi CRUD dokumen (`POST /api/documents`, `GET /api/documents`, `DELETE /api/documents/:id`) dengan SHA-256 idempotency dan transaksi ACID.
- **Hari 5–6 (Milestone 2 — Hybrid Retrieval Engine):**
  - Implementasi `vectorSearch` (`<=>`), `keywordSearch` (`tsvector` + `ts_rank`), dan `reciprocalRankFusion` ($k = 60$) + unit test khusus RRF.
  - Tambahkan parameter `mode` (`hybrid` | `vector` | `fts`) untuk perbandingan hasil.
- **Hari 7–9 (Milestone 3 — Grounded Generation, Citations & Streaming):**
  - Integrasi LLM di `POST /api/ask` menggunakan `systemInstruction` native.
  - Validasi sitasi deterministik (cek setiap `chunk_id` yang disitasi benar-benar ada di top-5).
  - *Closed-world refusal* & anti *prompt injection*, dukungan Streaming SSE (`stream: true`), timeout + retry backoff, serta pencatatan ke `query_logs`.
- **Hari 10–12 (Milestone 4 — Automated Eval Runner & Dokumentasi GitHub):**
  - Siapkan minimal 25 kasus uji di `evals/dataset.json` (15 faktual normal, 5 istilah/kode spesifik, 5 jebakan: 3 luar dokumen + 2 *prompt injection*).
  - Jalankan eval runner untuk membandingkan `vector` vs `hybrid`, simpan output ke `evals/latest-report.json`.
  - Rapikan `README.md` (diagram arsitektur, tabel benchmark, cara menjalankan via Docker Compose) dan pastikan tidak ada API key yang ter-commit.

---

## 6. Catatan Gaya Komunikasi & Cara Bimbingan

- Gunakan **bahasa Indonesia yang santai, jelas, dan membumi**, pakai analogi/studi kasus nyata.
- Hindari menumpuk jargon teknis tanpa penjelasan singkat (user masih baru di Python/`uv` dan terbiasa dengan ekosistem `npm`/Node.js, misalnya menyamakan `pyproject.toml` dengan `package.json` dan `uv run` dengan `npx`).
- **Utamakan bimbingan manual:** biarkan user mengetik perintah dan menulis kode sendiri agar benar-benar paham sebelum magang; jangan langsung men-generate semua kode sekaligus kecuali user memintanya secara eksplisit.
- Ingatkan user untuk memahami perintah-perintah `uv` penting seperlunya (`uv add`, `uv add --dev`, `uv sync`, `uv run`, dan cek CLI di `.venv\Scripts\*.exe`).
