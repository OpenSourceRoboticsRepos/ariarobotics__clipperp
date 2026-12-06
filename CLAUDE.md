# CLAUDE.md

## What this is

CLIPPER+ (Fathian & Summers, IEEE RA-L 2024): a fast maximal-clique algorithm for
outlier-robust global registration. Putative correspondences become graph vertices,
pairwise-consistent pairs become edges, and the maximum clique is the inlier set.
CLIPPER+ computes k-core numbers and a greedy heuristic clique (PMC-style), prunes all
vertices whose core number cannot belong to a larger clique, and runs the CLIPPER
continuous optimisation on the pruned graph. It returns a certificate when the clique is
provably maximum (heuristic == min(core bound, Welsh-Powell chromatic bound)).

## Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=ON -DBUILD_BINDINGS_PYTHON=ON
cmake --build build -j
./build/test/tests                       # GoogleTest suite (4 small graphs)
python3 -m pip install build/bindings/python   # -> import clipperpluspy
```

Dependencies: Eigen3, OpenMP; CMake FetchContent downloads googletest and pybind11 v2.9.2.
`BUILD_BINDINGS_MATLAB=ON` needs MATLAB (MEX).

Known upstream issue: `bindings/python/py_clipperplus.cpp` includes `clipper/clipper.h` and
`clipper/utils.h` (left over from the original CLIPPER repo) which do not exist; the Docker
build rewrites them to `clipperplus/...` in the image copy.

## Run

- C++: `clipperplus::find_clique(Eigen::MatrixXd adj)` -> `(std::vector<int> clique, CERTIFICATE)`.
- Python: `clipperpluspy.clipperplus_clique(adj) -> (size, clique, certificate)`,
  plus `find_heuristic_clique`, `clique_optimization`.
- `examples/python/demo_clipperp.py`, `demo_pointcloud_register.py` and the MATLAB demos
  need the paper's 7-Scenes/Sun3D/ETH correspondence data from Google Drive (see
  `examples/README.md`) in `examples/data/`.
- `test/matlab/test_dimacs.m` runs on the bundled `DIMACS9.mat`.

## Architecture

- `src/clipperplus_graph.cpp` — `Graph` (adjacency list + matrix), k-core numbers.
- `src/clipperplus_heuristic.cpp` — PMC-style heuristic clique, Welsh-Powell chromatic bound.
- `src/clique_optimization.cpp` — CLIPPER projected-gradient optimisation (OpenMP).
- `src/clipperplus_clique.cpp` — `find_clique`: the CLIPPER+ pipeline and certificates.
- `bindings/python`, `bindings/matlab` — pybind11 / MEX wrappers.
- `test/` — gtests, MATLAB tests (DIMACS), `data/bun10k.ply`.

## Docker (replication)

```bash
docker build --progress=plain -t osrr/ariarobotics__clipperp:demo .
docker run --rm --name osrr_clipperp osrr/ariarobotics__clipperp:demo
```

Default CMD `docker/run_demo.sh` runs (CPU only, ~1 min):
1. `build/test/tests` (upstream gtests, informational: clique1/clique2 fail on stale
   exact-vertex-set / certificate-type expectations) and `docker/gtest_cliques_check.py`
   (same graphs: valid clique of expected maximum size);
2. `docker/dimacs_benchmark.py` — Python port of `test/matlab/test_dimacs.m` on `DIMACS9.mat`,
   checks clique validity and omega ratio vs. known maximum clique sizes;
3. `docker/bunny_registration.py` — synthetic registration on `test/data/bun10k.ply`
   (random rigid transform, noise, 50-95 % outlier correspondences), consistency graph ->
   CLIPPER+ -> Arun pose, checks rotation/translation error.
4. `docker/sevenscenes_benchmark.py` on the paper's 7-Scenes kitchen graphs (244 pairs;
   from `/data/7-Scenes` if mounted, else gdown of the authors' 80 MB zip; `FETCH_DATA=0`
   skips) plus the upstream `examples/python/demo_clipperp.py 0 1`.
It prints `[demo] RESULT: PASS|FAIL`.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/ariarobotics__clipperp:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/ariarobotics__clipperp:demo osrr/ariarobotics__clipperp:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
