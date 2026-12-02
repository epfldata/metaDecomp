# metaDecomp: Succinct structure representations for efficient query optimization

Presented at **SIGMOD '26**: 2026 International Conference on Management of Data, Bengaluru, India, May 31–June 5, 2026.

Paper published in *Proceedings of the ACM on Management of Data (PACMMOD)*, Vol. 4, No. 3 (SIGMOD), Article 240 (Jun 2026), 27 pages. https://doi.org/10.1145/3802117.

Full technical report available at [technical-report.pdf](technical-report.pdf) / [arXiv:2603.15465](https://doi.org/10.48550/arXiv.2603.15465) / [EPFL Infoscience 20.500.14299/261601](https://infoscience.epfl.ch/handle/20.500.14299/261601).

## Prerequisites

* Scala 3.3.1 with sbt 1.10.2
* Oracle GraalVM 17.0.12 （the Java Virtual Machine (JVM) used to run the Java/Scala code）
* For [DPconv](https://github.com/utndatasystems/DPconv/tree/dc56bdc52c452bf86b3ac5c224b0176148c38757), [DuckDB](https://github.com/duckdb/duckdb/tree/7c039464e452ddc3330e2691d3fa6d305521d09b), and [Yannakakis+](https://github.com/ChampionNan/DuckDBYanPlus/tree/38d165ee6dac9db621616121b09bb591fdd67065): CMake 4.0.3, GNU Make 3.81, clang 20.1.3
* For join tree enumeration with traditional GYO algorithms (implemented by [SparkSQL+](https://github.com/hkustDB/SparkSQLPlus/tree/f22188bba4e971da6defb97c983e06e18e66fd7a)): Maven 3.8.6
* For LearnedRewrite, LLM-R2, and reproducing the figures: Python 3.10.1
* For enumeration: curl, jq, and GNU timeout (`brew install coreutils` on macOS supplies `gtimeout`)
* For paper compilation: latexmk and TeX Live with plain generic, science, publishers, LaTeX extra, and extra fonts packages

> [!important]
> Please execute all the following commands from the root directory of the repository. **The experiment results reported in the paper were measured on macOS.** The commands and scripts were written on macOS Tahoe 26.0.1 with zsh 5.9 / GNU bash 3.2.57(1). On other operating systems, adapt the commands and scripts as needed or use the supplied Docker image.

## Setting up Docker (Optional)

Follow this section only if you want to run the workflow in Docker. For native setup, skip to the dataset and system setup instructions below.

With Docker and Docker Compose installed, build the image from the repository root:

```bash
docker compose build
```

The container defaults to 48 GB of memory, with JVM and DuckDB memory limits of 40 GB each. These limits share the container's memory; they are not reserved allocations. On Docker Desktop, give its VM at least 48 GB of memory for a full run. Set `DOCKER_MEMORY`, `JVM_MEMORY`, and `DUCKDB_MEMORY` to adjust the limits. Each accepts a value with a unit, such as `48g`, `40g`, or `4096m` (`g` for gigabytes, `m` for megabytes). For example:

```bash
DOCKER_MEMORY=48g JVM_MEMORY=40g DUCKDB_MEMORY=40g docker compose run --rm artifact
```

The repository is mounted at `/workspace`, so results and datasets persist on the host. Named volumes keep Linux builds and caches separate from native host builds. Docker uses the host's ARM64 or x86-64 architecture by default.

## One-click reproduction of the paper

For native execution (without using Docker), install the prerequisites above and run from the repository root:

```bash
bash reproduce.sh
```

For Docker execution, build the image as described above, then run:

```bash
docker compose run --rm artifact
```

The script sets up data and systems, runs experiments, organizes CSVs, generates figures and tables, and compiles `main-full.pdf`. It prints progress and copyable commands to resume individual system/benchmark runs. Results are stored in `experiment-results/runs/<timestamp>/`, including `pipeline.log`, CSVs, `figures/`, `tables/`, and `paper/main-full.pdf`.

Note that, for LLM-R2 and LearnedRewrite, by default, `REWRITE_MODE=saved` uses the existing SQL and optimization timings that we obtained with `llm-r2`, and measures execution times anew. To regenerate both rewrites and optimization timings (by actually calling an LLM again), use `REWRITE_MODE=fresh`. Before running, set your OpenAI API key in the same shell.

> [!caution]
> Note that this makes API calls to ChatGPT and may incur costs. Make sure you have enough quota and are aware of the costs before running the script. As a rough estimation, our experience is that one full run of all queries in all benchmarks costs approximately 2 USD.

```bash
export OPENAI_API_KEY="your-api-key"
REWRITE_MODE=fresh bash reproduce.sh
```

For Docker execution with fresh rewrites:

```bash
export OPENAI_API_KEY="your-api-key"
REWRITE_MODE=fresh docker compose run --rm artifact
```

Fresh mode installs the rewrite dependencies, uses the included trained checkpoint and Java rewriter, and downloads `all-MiniLM-L6-v2` on first use. LLM-R2 calls the OpenAI API and incurs API charges; LearnedRewrite does not need an API key. Fresh runs replace the corresponding SQL and optimization timings in `llm-r2`; unselected queries retain their previous values. To restore the saved measurements, extract the downloaded ZIP again. The benchmark/query selection also applies to rewrite generation. Restart commands retain `REWRITE_MODE`.

To run stages individually, reuse one result directory:

```bash
export RESULTS_DIR="$PWD/experiment-results/<subfolder-name>"
bash reproduce.sh setup
bash reproduce.sh experiments
bash reproduce.sh figures
bash reproduce.sh paper
```

If you need to run only a subset of experiments instead of all (e.g., for preliminary testing or debugging purposes):

```bash
REPEAT_TIMES=1 bash reproduce.sh experiments job-original '01[ab][.]sql'
```

Use the variable `SYSTEMS` to select systems, for example `SYSTEMS=metadecomp`. To select multiple systems, put their names in one quoted, space-separated value:

```bash
SYSTEMS="metadecomp duckdb yanplus" bash reproduce.sh experiments
```

Figures require results for all four benchmarks to be present. In Docker, use `docker compose run --rm artifact` in place of `bash reproduce.sh`. Set `RESULTS_DIR` to a container path such as `/workspace/experiment-results/<subfolder-name>`.

## Manual workflow

The following sections remain available for individual setup and experiment steps instead of the one-click master script.

## Setup

### Datasets, benchmark queries, cardinality estimation, folder structures

Given the need to convert datasets to DuckDB and the large sizes of required files, we provide them all in a setup script. Please run the following script to set up the folder structures and download the files. Note that these files take approximately 26 GB of storage space in total.
```
bash src/main/scripts/setup.sh
```

This script will download and unzip the files for the benchmarks, and create folders to be used to store experiment results. After running this script, the folder structure should look like the following:
```
metaDecomp (root)
|- benchmarks
   |- dsb
   |- job-large
   |- job-original
   |- musicbrainz
|- datasets
   |- dsb
   |- imdb
   |- musicbrainz
|- experiment-results
   |- figures
   |- join-trees
...
```
If this is not the case (e.g., some new folder is created as the zip file is unzipped), please move the folders accordingly.

The DSB dataset and queries are generated using the code in https://github.com/microsoft/dsb.
The IMDB dataset (for JOB and JOBLarge) comes directly from http://event.cwi.nl/da/job/imdb.tgz.
The Musicbrainz dataset was downloaded from https://data.metabrainz.org/pub/musicbrainz/data/fullexport/ on September 19, 2025 and converted to the format of DuckDB.
The queries are generated using the code in https://github.com/Manciukic/postgres-gpuqo/tree/master/scripts/databases/musicbrainz.
All cardinality information is formatted in the same way as in https://github.com/utndatasystems/DPconv.
These files that we use in the experiment can all be downloaded using the setup script. No further action is required.

### System setup

After setting up the datasets, use this script to set up all systems and plotting dependencies:

```bash
bash src/main/scripts/setup-systems.sh
```

This requires Git, wget, unzip, Java 17 (Oracle GraalVM 17.0.12), sbt, Maven, Python 3.10.1, a C++20 compiler, CMake, and Make. It clones the baseline revisions listed below, builds the required binaries, downloads LLM-R2, installs Python dependencies in `src/main/python/venv`, and stages Scala. Existing checkouts are retained, and build commands run each time so source adjustments are compiled. Set `BUILD_JOBS` (default: 2), `CXX`, or `JVM_MEMORY` (default: `40g`) as needed.

The following sections describe how to set up each system manually.

### DPconv (for both DPconv and UnionDP)

We adapted the code of [DPconv](https://github.com/utndatasystems/DPconv/tree/dc56bdc52c452bf86b3ac5c224b0176148c38757) for us to use for our experiments. We also included an implementation of UnionDP on top of the code of DPconv. This adapted version is given in another repository, which is a fork of the original DPconv repository.

First clone the repository:
```
git clone https://github.com/zhekai-jiang/DPconv.git
```

There should then be a folder DPconv under the root directory of this repository:
```
metaDecomp (root)
|- DPconv
   |- queries
   |- src
   |- ...
...
```

Then, build DPconv, as per the instructions in [the original DPconv repository]((https://github.com/utndatasystems/DPconv/tree/dc56bdc52c452bf86b3ac5c224b0176148c38757)):
```
cd DPconv/src
mkdir -p build
cd build
cmake ..
make
```

### DuckDB

We slightly modified the code of [DuckDB](https://github.com/duckdb/duckdb/tree/7c039464e452ddc3330e2691d3fa6d305521d09b) to measure the optimization time. The modified code is given in another repository, which is a fork of the original DuckDB repository.

First clone the repository:
```
# Remember to change back to the root of the project repository
git clone https://github.com/zhekai-jiang/duckdb.git
```

There should then be a folder duckdb under the root directory of this repository:
```
metaDecomp (root)
|- duckdb
   |- benchmark
   |- data
   |- examples
   |- ...
...
```

Then, simply run `make` to build the project:
```
cd duckdb
make
```

### DuckDBYanPlus (for Yannakakis+)

Simply clone the repository of [DuckDBYanPlus](https://github.com/ChampionNan/DuckDBYanPlus) as is and checkout the commit we use in our experiments:
```
# Remember to change back to the root of the project repository
git clone https://github.com/ChampionNan/DuckDBYanPlus.git
cd DuckDBYanPlus
git checkout 38d165e
```

This is implemented on top of DuckDB. The pinned checkout is missing optional test and Parquet files, so disable those components and build only the command-line shell:
```bash
mkdir -p build/release
cd build/release
cmake -DBUILD_UNITTESTS=OFF -DSKIP_EXTENSIONS=parquet ../..
cmake --build . --target shell
```

### LLM-R2 (for LLM-R2 and LearnedRewrite)

We use the code from the authors of LLM-R2, which contains the models and scripts for both LLM-R2 and LearnedRewrite. We adapted the code to run the experiments on the benchmarks used in this paper.

First download the code:
```
# Remember to change back to the root of the project repository
wget "https://drive.usercontent.google.com/download?id=1z4pPsONM99HoVmpSSOyugVf62MslEUbE&export=download&confirm=t" -O "llm-r2.zip"
mkdir llm-r2
unzip "llm-r2.zip" -d llm-r2
rm llm-r2.zip
```

There should then be a folder llm-r2 under the root directory of this repository:
```
metaDecomp (root)
|- llm-r2
   |- data
   |- rules_for_selected
   |- src
   |- ...
...
```

Install the rewrite dependencies:

```bash
cd llm-r2
python -m venv venv
venv/bin/pip install -r requirements.txt
cd ..
```

### SparkSQL+ (join tree enumeration by the traditional GYO algorithm)

Clone the SparkSQLPlus repository, checkout the commit we use in our experiments, and build the project:
```
# Remember to change back to the root of the project repository
git clone https://github.com/hkustDB/SparkSQLPlus.git
cd SparkSQLPlus
git checkout f22188bba4e971da6defb97c983e06e18e66fd7a
mvn clean package -DskipTests=true
```

### Python (for Learned Rewrite, LLM-R2, and plotting figures)

Create and activate a virtual environment:
```
# Remember to change back to the root of the project repository
python -m venv src/main/python/venv
source src/main/python/venv/bin/activate
```

Install the required dependencies:
```
pip install -r src/main/python/requirements.txt
```

## Experiments

### Query optimization and execution

#### metaDecomp

```
sbt -mem 32000 "runMain experiments.runner.MetaDecompRunner"
```
(`-mem 32000` indicates a limit of 32,000 MB of memory for the JVM. This can be adjusted based on the amount of available memory in your system. For certain queries in JOBLarge, such a large memory may be required due to need to load the cardinality estimation of a very large number of possible intermediate results.)

Optionally select a benchmark and then a query filename regex. Omitting the benchmark runs all benchmarks; omitting the regex runs all queries in the selected benchmark. The regex matches the entire filename, including `.sql`:

```bash
sbt -mem 32000 "runMain experiments.runner.MetaDecompRunner job-original"
sbt -mem 32000 "runMain experiments.runner.MetaDecompRunner job-original 01[ab][.]sql"
```

The other optimization/execution runners support the same arguments. For UnionDP, keep `UnionDP` before the benchmark name.

You can override `REPEAT_TIMES` (default: 10), `DUCKDB_MEMORY` (default: `40g`), and `RESULTS_DIR` (default: `experiment-results`). For example, run one repetition of a query with a smaller memory limit and separate results:

```bash
mkdir -p experiment-results/smoke/join-trees
RESULTS_DIR="$PWD/experiment-results/smoke" REPEAT_TIMES=1 DUCKDB_MEMORY=4g \
  sbt -mem 4096 "runMain experiments.runner.MetaDecompRunner job-original 01a[.]sql"
```

The results are stored in `experiment-results/metadecomp-opt-{dsb, job-original, musicbrainz, job-large}-<timestamp>.csv`

#### DPConv

```
sbt "runMain experiments.runner.DPconvRunner"
```

The results are stored in `experiment-results/dpconv-opt-{dsb, job-original, musicbrainz, job-large}-<timestamp>.csv`

#### DuckDB

```
sbt "runMain experiments.runner.DuckDBRunner"
```

The results are stored in `experiment-results/duckdb-{dsb, job-original, musicbrainz, job-large}-<timestamp>.csv`

#### UnionDP

```
sbt "runMain experiments.runner.DPconvRunner UnionDP"
```

The results are stored in `experiment-results/uniondp-opt-{dsb, job-original, musicbrainz, job-large}-<timestamp>.csv`

#### Yannakakis+

```
sbt "runMain experiments.runner.DuckDBYanPlusRunner"
```

The results are stored in `experiment-results/yanplus-opt-{dsb, job-original, musicbrainz, job-large}-<timestamp>.csv`

#### LLM-R2

The Scala runner below uses the downloaded rewrites and optimization timings by default. If you want to regenerate them first, run from the repository root:

```bash
export OPENAI_API_KEY="your-api-key"
(cd llm-r2 && venv/bin/python -u llm_r2_rewriter_pg.py)
```

Optionally append a benchmark and query filename regex, such as `job-original '32a[.]sql'`, to the Python command. Omitting the benchmark runs all four; omitting the regex runs all queries. Selected queries replace their downloaded rewrites and optimization timings in the CSVs; unselected queries retain their previous values.

Then measure execution times from the repository root (no API key is needed for this step):

```
sbt "runMain experiments.runner.LLMR2Runner"
```

The results are stored in `experiment-results/llm-r2-opt-{dsb, job-original, musicbrainz, job-large}-<timestamp>.csv`

#### LearnedRewrite

The Scala runner below uses the downloaded rewrites and optimization timings by default. If you want to regenerate them first, run from the repository root:

```bash
(cd llm-r2 && venv/bin/python -u learned_rewriter_pg.py)
```

The optional benchmark/query arguments and CSV replacement behavior are the same as for LLM-R2. LearnedRewrite does not require an API key.

Then measure execution times from the repository root:

```
sbt "runMain experiments.runner.LearnedRewriteRunner"
```

The results are stored in `experiment-results/learned-rewrite-opt-{dsb, job-original, musicbrainz, job-large}-<timestamp>.csv`

### Exact vs misestimated cardinalities

The generated misestimated cardinalities are stored in `benchmarks/{dsb,job-original}/cardinalities/misestimated/`. To run the experiments with misestimated cardinalities, use the following command:

```bash
sbt "runMain experiments.runner.MetaDecompRunner misestimated job-original 16d[.]sql"
sbt "runMain experiments.runner.DPconvRunner misestimated job-original 16d[.]sql"
sbt "runMain experiments.runner.DPconvRunner UnionDP misestimated job-original 16d[.]sql"
```

The results are stored in `{metadecomp,dpconv,uniondp}-misestimated-<benchmark>-<timestamp>.csv`.

### Join tree enumeration

#### metaDecomp

```bash
bash src/main/scripts/enumerate-join-trees-metadecomp.sh
```

Alternatively, select a benchmark and queries:

```bash
bash src/main/scripts/enumerate-join-trees-metadecomp.sh job-original '01[ab][.]sql'
```

Both enumeration scripts accept `[benchmark] [query filename regex]`, like the optimization runners. Omitting the benchmark runs all benchmarks; the regex matches the entire filename, including `.sql`.

Both scripts also accept environment variables `REPEAT_TIMES` (default: 10), `RESULTS_DIR` (default: `experiment-results`), `JVM_MEMORY` (default: `40g`), and `ENUM_TIMEOUT_SECONDS` (default: 3600).

The results are stored in `experiment-results/metadecomp-enum-{dsb, job-original, musicbrainz, job-large}.csv`

#### Traditional GYO algorithm (implemented by SparkSQL+)

```
bash src/main/scripts/enumerate-join-trees-sparksqlplus.sh
```

The results are stored in `experiment-results/sparksqlplus-enum-{dsb, job-original, musicbrainz, job-large}.csv`

## Figures and tables

After obtaining experiment results, the figures in the paper can be reproduced as follows. All figures will be stored in subdirectories under `experiment-results/figures` as PDF files.

Before executing the scripts below, please remove timestamps from generated CSV files. For example, rename `experiment-results/metadecomp-opt-dsb-2025-10-16T17-24-04.csv` to `experiment-results/metadecomp-opt-dsb.csv`.

Alternatively, use the script below to copy results to the filenames expected by the plots. It keeps the original files and selects the latest timestamp for each system and benchmark:

```bash
python3 src/main/python/organize-results.py
```

Set `RESULTS_DIR` to organize results in a different directory.

### Optimization time – Figure 8

```
python src/main/python/plot-opt-time.py
```

### Comparison of the costs of optimal width-1 query plans and those of the gloally optimal plans – Figure 9

```
python src/main/python/plot-cost-ratio.py
```

### All speedups – Figures 10, 11, 14, 16, 18, 20, 22, and 24
```
python src/main/python/plot-overall-speedups-stacked.py
python src/main/python/plot-speedups-individual.py
```

### Scatter plots comparing overall query evaluation time – Figures 12, 15, 17, 19, 21, 23, and 25

```
python src/main/python/plot-scatter-all.py
python src/main/python/plot-scatter-individual.py
```

### Join tree enumeration – Figure 13

```
python src/main/python/plot-enum-time.py
```

### Query evaluation statistics – Table 3

```bash
python src/main/python/generate_summary_table.py
```

This writes `experiment-results/tables/tab-results.tex` using all four acyclic benchmarks and seven methods. Set `RESULTS_DIR` to use another result directory. The `figures` stage generates this table automatically; the `paper` stage installs it with the figures before compiling `main-full.pdf`.

To update the table in the checked-in paper sources after manual generation:

```bash
cp "${RESULTS_DIR:-experiment-results}/tables/tab-results.tex" paper-latex/figs/exp/tab-results.tex
```

### Exact vs misestimated cardinalities – Table 4

```bash
python src/main/python/generate_misestimation_table.py
```

This writes `experiment-results/tables/tab-misestimation.tex` from the normalized exact and misestimated CSVs for metaDecomp, DPconv, and UnionDP on DSB and JOB. Set `RESULTS_DIR` to use another result directory. The `figures` stage generates the table, and the `paper` stage installs it before compilation.

To update the checked-in paper table after manual generation:

```bash
cp "${RESULTS_DIR:-experiment-results}/tables/tab-misestimation.tex" paper-latex/figs/exp/tab-misestimation.tex
```
