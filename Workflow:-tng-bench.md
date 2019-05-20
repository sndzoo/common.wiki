## Workflow

### Step 1: Archive raw results
```sh
cd ~/sndzoo/common/scripts

# run ./archive_results.sh $SOURCE_DIR $TARGET_NAME
./archive-results.sh ../../ds_nfv_sec02/experiments/results/ 2019-05-17-zoo_sec02

# output
Archiving tng-bench results...
SOURCE_DIR=../../ds_nfv_sec02/experiments/results/
TARGET_DIR=/home/manuel/nfv-benchmarking-result-archive/2019-05-17-zoo_sec02
tar: Removing leading '../../' from member names
tar: Removing leading '/' from member names
----------------------------------
/home/manuel/nfv-benchmarking-result-archive/2019-05-17-zoo_sec02
├── [2.9K]  original_ped.yml
├── [408M]  prometheus-data.tar.gz
├── [ 48M]  raw_results.tar.gz
└── [3.3M]  result_ec_metrics.csv

0 directories, 4 files
----------------------------------
Done.
```

### Step 2: Export Prometheus data
```sh

```