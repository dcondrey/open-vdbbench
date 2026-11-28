# WARM preliminary results

Raw `vectordbbench warm` output for Performance768D1M (Cohere 1M, 768D, cosine, k=100) on a GCP n2-highmem-8 (8 vCPU Intel Xeon 2.60 GHz, 64 GB, Ubuntu 24.04) with nothing else running. Client: warm-python 0.7.5 (PyPI), source tag py-v0.7.5, from infino-ai/VectorDBBench#17. One file per `--ef-search` value (120, 128, 150, 200, 300, 500, 800, and a repeat `rep2-ef800`), plus one `mapped-ef128` file from `--residency mapped`; the sweep was one session, with the index built once by the ef 128 run and reused with `--skip-drop-old --skip-load`.

Edits to the CLI output: the local index directory in `path` is replaced by `<index dir>`, and the empty `note` of each file now names the wheel, tag and machine. No measured value was changed.

Recall is deterministic for a saved index. `probe.py` and `probe-output.txt` are an offline recall probe of the saved index at ef 100 to 2000 with the same queries and ground truth. QPS and latency were measured on an idle machine in a single session; the repeat of ef 800 agrees with the first pass within 1%.

These are not board results. A collection run for this engine replaces this directory.

`memory-evidence.txt` holds the log excerpts behind the memory statements: the logged index payload (1263170028 bytes) and the available-memory samples of the heap run and the `--residency mapped` run.

Compared with the earlier warm-python 0.6.4 files (Apple M4, shared machine): recall@100 is lower at every ef (0.8995 against 0.9090 at ef 120, 0.9885 against 0.9931 at ef 800), insert took 86.3 s against 48.9 s, and concurrency 20 was not run. Times are not comparable across the two machines.
