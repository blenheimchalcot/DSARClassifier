DSARClassifier: local fixes from running a live case on Windows 11 (based on 0.3.1, commit b69303b)
 
Bugs: please fix upstream
 
1. Adding PSTs to a case corrupts existing emails (chunking/pst.py). ingest skips non-PST files that were already ingested, but always re-reads every PST. On the second pass, the paragraph de-duplication finds each email's paragraphs recorded against its own chunk and treats them as duplicates. Existing email chunks get overwritten with the "[All paragraphs already classified…]" placeholder, or cut down to their short lines, and scored chunks fall out of scope. On our case, in-scope emails dropped from 2,905 to 2,139 and we had to re-ingest. Fix: treat origin == chunk_id as not a duplicate. A regression test is in tests/test_dedupe.py.
2. Windows path separators:
   - qa.py: the "excluded folder" check assumes /, so files under skipped folders are reported as unaccounted. Fixed with Path.is_relative_to.
   - provenance.py, scope_filter: the prefix is built with /, so classify_scope.include_paths and exclude_paths never match on Windows. Fixed with relative_to(...).as_posix().
3. Web app / Personal Data Reviewer on Windows (new in 0.3.x):
   - personal_data_report.py:112: review-stack files are written without newline="", so Windows converts line endings to CRLF and you get "written file does not match the item's text". This breaks review stacks.
   - toolbox/redaction/web.py:71: strftime("%-d") is glibc-only, so the Report page throws a 500 error on Windows.
   - tests/test_disclosure.py: two assertions split paths on /, which is a problem in the test only.
4. Classification timeouts on CPU-only machines (classify.py). The 300-second httpx timeout is hard-coded. A long chunk plus an evidence retry exceeds it, and the failure is logged with an empty message, because str() of a timeout is blank. Fix: a DSAR_OLLAMA_TIMEOUT environment variable, and logging with %r. With 1,200 seconds, 141 of 142 repeat failures then succeeded.
 
Still broken on Windows (not fixed)
- init-case uses chmod 700, which does nothing on Windows, so case folders inherit wide NTFS permissions. doctor also skips its permissions check there. Both tests fail (test_init_case, test_data_dir). This needs an icacls/ACL approach.
- OPERATIONS §2 shows dsar attachments --config, but attachments has no --config option.
- qa classify doesn't know about classify --exclude (below), so it reports excluded chunks as "not yet classified".
 
New commands added (optional: adopt or ignore)
- dsar rematch [--apply | --revert]: narrows alias matches to the current alias list without re-ingesting. It only narrows, is reversible, and keeps the original flags in an alias_rematch table. Limitation: it can't re-check unsaved header fields.
- dsar classify --exclude GLOB: adds exclusions for a single run from the command line, logged in the audit log, so case configs don't need editing.
- dsar classify --plan now also breaks the count down by source type (chunks and items, pending and done).
- dsar file-stats [--subdir X]: a per-file CSV of size, chunks, alias matches, subject mentions and how many are scored. It prints only totals to the terminal.
- dsar qa collect <qa_ingest csv>: copies every flagged file into output/qa_review_<time>/<check>/, hash-checked, with an index.csv, for manual review.