# CLAUDE.md

## What this is

TreeLoc (Jung, Chebrolu, Carvalho de Lima, Oh, Fallon, Kim, "TreeLoc: 6-DoF LiDAR Global Localization in Forests via
Inter-Tree Geometric Matching", ICRA 2026): learning-free LiDAR place recognition and 6-DoF pose recovery in forests
from tree-level observations (tree axis, base location, DBH) produced by RealtimeTrees. Two descriptors: a radial
Tree Distribution Histogram (TDH) for coarse retrieval (chi-squared distance, top `histogram_k`), and a hashed 2D
triangle descriptor for fine verification; the 2D alignment is then lifted to 6-DoF using tree axes and base heights.

## Layout

- `tree_localization_main.cpp` - CLI entry, calls `treeloc::RunLocalizationCli`.
- `src/app.cpp` - evaluation loop: builds descriptors for every frame (OpenMP), then for each query frame searches
  frames at least 50 indices older, ground truth = any such frame within `spatial_threshold` (10 m) in
  `trajectory.txt`; prints Recall@1, max F1, AUC, Recall@100% precision, 3-DoF/6-DoF success and errors, timings.
- `src/config.cpp` (minimal YAML parser), `src/io.cpp` (trajectory + `TreeManagerState_<i>.csv` by header name),
  `src/geometry.cpp`, `src/matching.cpp` (TDH, triangle hashing, RANSAC-style alignment); headers in `include/treeloc/`.
- `config/default.yaml` - all thresholds; `dataset_root: oxford_single_evo` (resolved relative to the config file).
- `oxford_single_evo/` - bundled Oxford Forest "Evo" sequence (77 MB): `trajectory.txt` (2336 poses) + one CSV per frame.
- `nanoflann.hpp` - vendored KD-tree.
- `.gitignore` ignores everything (`*`) except the listed upstream files: new files need `git add -f`.

## Build / run (upstream)

```bash
sudo apt install build-essential cmake libeigen3-dev
cmake -S . -B build && cmake --build build -j
./build/tree_localization_main                         # config/default.yaml, bundled data
./build/tree_localization_main /path/to/dataset config/default.yaml
```

## Docker (replication)

- `Dockerfile` (`ubuntu:22.04`, `build-essential cmake libeigen3-dev libomp-dev`): Release build with
  `--build-arg JOBS` (default 3), non-root user `treeloc`, CMD `docker/run_demo.sh`. CPU only, no download.
- `docker/run_demo.sh`: runs the evaluation on the bundled data, tees the output to `$TREELOC_OUT` (default a
  `mktemp -d` dir), prints `[demo] RESULT: PASS` if exit code is 0 and Recall@1 >= `TREELOC_MIN_RECALL` (0.5).
- `.dockerignore` excludes `build/` and `.git`.

```bash
docker build -t osrr/minwoo0611__treeloc:demo .
docker run --rm --cpus=3 -e OMP_NUM_THREADS=3 osrr/minwoo0611__treeloc:demo
```

Observed (3 CPUs, ~35 s): 1715 queries, Recall@1 0.9114, max F1 0.9630, AUC 0.9908 (paper Table I, Evo:
0.907 / 0.966 / 0.992); Success_6dof 0.9615, 6-DoF error 0.087 m / 0.43 deg; matching 19 ms per frame.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/minwoo0611__treeloc:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/minwoo0611__treeloc:demo osrr/minwoo0611__treeloc:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
