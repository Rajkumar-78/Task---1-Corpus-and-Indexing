# Part 1 - Task 1: Corpus and Indexing
Branch: `git checkout -b feature/knowledge-assistant`
```bash
pip install -r requirements.txt
python scripts/generate_corpus.py          # 52 files (20 PDF, 18 DOCX, 14 CSV) + sources.md   (already included)
python scripts/ingest.py --reset --twice   # expected: 52 files | 414 chunks | run 2: 52 unchanged, 0 re-indexed
pytest -q                                  # tests/test_ingest.py
```
Delivers: corpus + `sources.md`; stable chunk ids `<sha1(path)[:10]>-<index>`; metadata (file, type, title, page/row, heading, file_hash);
CSV rows -> text chunks (`question: ...; answer: ...`); ingestion summary (files, chunks, time, skipped); incremental indexing (SHA-256 manifest;
changed files re-indexed, deleted files removed, embedder change triggers full rebuild). Captured output: `docs/ingestion_log.txt`.
Note: 414 chunks (not 640) because PDF/DOCX are short and CSV rows are 1 chunk each - the count depends on the corpus.
