# WARM preliminary results

Raw `vectordbbench warm` output for Performance768D1M (Cohere 1M, 768D, cosine, k=100) on a GCP n2-highmem-8 (8 vCPU Intel Xeon 2.60 GHz, 64 GB, Ubuntu 24.04) with nothing else running. Client: warm-python 0.7.5 (PyPI), source tag py-v0.7.5, from infino-ai/VectorDBBench#17 at commit 760e0f6, which builds with WARM's `max-recall` profile. One file per `--ef-search` value (120, 128, 150, 200, 300, 500, 800, and a repeat `rep2-ef800`), at concurrency 1 and 10. The index was built once by the ef 128 run and reused with `--skip-drop-old --skip-load`. Extra files: `mem-heap` and `mem-mapped` (concurrency 10 at ef 128 for the memory evidence), `c20-ef128` (concurrency 20, heap residency), `mapped-c20-ef128` and `mapped-ef128` (`--residency mapped`).

Edits to the CLI output: the local index directory in `path` is replaced by `<index dir>`, and the empty `note` of each file now names the wheel, tag, client commit and machine. No measured value was changed.

Build profile: warm-python 0.7.0 made a faster `standard` build profile the default. On this machine and dataset it lowers recall@100 by 0.5 to 1.1 points at every ef against warm-python 0.6.4 and 0.6.8, which build the `max-recall` graph. A `VectorIndex` built on 0.7.5 with `build_profile="max-recall"` reproduces the 0.6.4 recall exactly. The files here use `max-recall`; the fit takes about 400 s against about 145 s for `standard`.

Recall is deterministic for a saved index. `probe.py` and `probe-output.txt` are an offline recall probe of the saved index at ef 100 to 2000 with the same queries and ground truth. QPS and latency were measured on an idle machine in a single session; the repeat of ef 800 agrees with the first pass within 3%.

These are not board results. A collection run for this engine replaces this directory.

`memory-evidence.txt` holds the log excerpts behind the memory statements: the logged index payload (1263170028 bytes) and the available-memory samples of the heap and `--residency mapped` runs.

Compared with the earlier warm-python 0.6.4 files (Apple M4, shared machine): recall@100 is identical at every ef to four decimals. Times are not comparable across the two machines.
