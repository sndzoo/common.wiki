## Workflow: Experiment execution

You can reproduce all experiments that are designed to be executed with our NFV benchmarking automation framework [tng-bench](https://github.com/sonata-nfv/tng-sdk-benchmark) using two separated Linux machines.

### Step 0: Preparations

First, you need to [install the tng-bench platform](https://github.com/sonata-nfv/tng-sdk-benchmark/wiki/Setup-execution-platform-(vim-emu)) together with [vim-emu](https://osm.etsi.org/wikipub/index.php/VIM_emulator) and configure your testbed as described in this [guide](https://github.com/sonata-nfv/tng-sdk-benchmark/wiki/Setup-execution-platform-(vim-emu)).

Once your testbed is installed you can clone SNDZoo's [common](https://github.com/sndzoo/common) repository and pull the used VNFs (this should be done on both machines of the testbed):

```sh
# 1. clone SNDZoo common
$ git clone https://github.com/sndzoo/common.git

# 2. pull VNF images
$ cd common/vnfs/
$ ./pull.sh
```

### Step 1: Experiment execution

Next, you need to clone the repository of the data set you want to replicate. In this example we use [`ds_nfv_sec01`](https://github.com/sndzoo/ds_nfv_sec01) (this is only needed on the machine on which you installed tng-bench). In the repository, you find all configurations needed to rerun the experiment using tng-bench:


```sh
# 1. clone data set repository with experiment definitions
$ git clone https://github.com/sndzoo/ds_nfv_sec01.git

# 2. run the experiment using tng-bench
$ cd ds_nfv_sec01/experiments
# test run can be done with (tng-bench -p peds/zoo_sec01.yml --max-experiments 1)
$ tng-bench -p peds/zoo_sec01.yml
```

Experiment runtimes of the published data sets can easily be > 80 hours!

## Workflow: Result collection

### Step 1: Archive raw results
```sh
cd ~/sndzoo/common/scripts

# run ./archive_results.sh $SOURCE_DIR $TARGET_NAME
./archive-results.sh ../../ds_nfv_sec01/experiments/results/ 2019-05-17-zoo_sec01
```

### Step 2: Export Prometheus data
```sh
source venv_tango/bin/activate
# switch to correct folder
cd nfv-benchmarking-result-archive/2019-05-17-zoo_sec02/

tar -xvzf prometheus-data.tar.gz --strip-components=4
chmod -R 777 prometheus-data
mkdir timeseries

# start a Prometheus instance pointing to the extracted data
docker run --rm -d -p 9090:9090 -v "$(pwd)"/prometheus-data:/prometheus --name prometheus prom/prometheus

# run export script (test: prom2csv -t result_ec_metrics.csv --output timeseries --limit 1)
ntfy done prom2csv -t result_ec_metrics.csv --output timeseries

# clean up
docker rm -f prometheus
tar -czvf timeseries.tar.gz timeseries/
rm -rf timeseries
sudo rm -rf prometheus-data
```

## Workflow: Tranlate/format collected data for SNDZoo

```sh
# use transofrm script
cd ~/sndzoo/common/scripts
# run the trnasformation
./transform_to_zoo.sh ~/nfv-benchmarking-result-archive/2019-05-20-zoo_sec02/ ~/sndzoo/ds_nfv_sec02
```

Final format:

```
ds_nfv_sec01
├── [git] meta/ped.yml							# defintion of the executed experiment
├── [git] meta/ts_metrics.yml					# file that explains how Prometheus was dumped
├── [git] meta/platform_hw_info.xml				# the hardware of the execution platform(s) (sudo lshw)
├── [git] meta/platform_sw_info_os.txt			# infos about the used software (dpkg -l | grep ^ii)
├── [git] meta/platform_sw_info_pkg.txt			# infos about the used software (cat /etc/os-release)
├── [dvc] data/csv_experiments.csv				# synopsis of experiment results (one row per experiment)
├── [dvc] data/csv_timeseries.tar.gz			# time series CSVs (as tar because >200,000 files)
├── [dvc] data/raw_records.tar.gz				# RAW data: Logfiles, probe results etc.
├── [dvc] data/raw_prometheus_data.tar.gz		# RAW data: Prometheus database files
├── [git] LICENSE
├── [git] .gitignore
└── [git] README.md								# documentation
```

##  Workflow: Upload/Update data set to the SNDZoo

### Initial data set upload

```sh
# clone git repo and change to folder
dvc init
git commit -s -a -m "Inititalized DVC"

# configure remotes (default https for public pulls, and Amzon S3 for write)
dvc remote add -d sndzoo https://sndzoo.s3.amazonaws.com/test_ds_nfv_sec01
dvc remote add upload s3://sndzoo/test_ds_nfv_sec01
git commit -s -a -m "Configured DVC"

# add files
dvc add data/csv_experiments.csv
dvc add data/csv_timeseries.tar.gz
dvc add data/raw_prometheus_data.tar.gz
dvc add data/raw_records.tar.gz

git add data/.gitignore
git add data/csv_experiments.csv.dvc
git add data/csv_timeseries.tar.gz.dvc
git  add data/raw_prometheus_data.tar.gz.dvc
git add data/raw_records.tar.gz.dvc
git commit -s -a -m "Added first data files"

# upload files (push to http not supported)
dvc push -r upload
git push
```

### Update data set

```sh
cd ds_nfv_sec01/
# get latest version
git pull
dvc pull

# update files manually or with transformation script

# commit and push changes
git status
dvc status

dvc add data/csv_experiments.csv
dvc add data/csv_timeseries.tar.gz
dvc add data/raw_prometheus_data.tar.gz
dvc add data/raw_records.tar.gz

git status
git add data/*.dvc
git commit -s -a -m "updated data set"

dvc push -r upload
git push
```

## Further information

### Configure DVC for use with Amazon S3

```sh
# configure credentials
mkdir .aws
vim .aws/credentials
# include
[default]
aws_access_key_id=TODO
aws_secret_access_key=TODO
```
