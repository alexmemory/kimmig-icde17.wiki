Download, configure and run the iBench experiments.
1. Download and uncompress [xProUni.tgz](https://linqs-data.soe.ucsc.edu/project/cmd/xProUni.tgz).  The resulting `xProUni` folder contains the parameter settings for the iBench experiments and hold the results of the experiments.
2. Edit `cmd/config/pipeline/icde17.yaml`:
  * Set `pipelines_dir` to the directory now containing `xProUni`
  * Set `user` under `permdbms` to the user name you chose when installing Perm.
3. The `active` section of the file `cmd/config/pipeline/icde17.yaml` determines which experiments will run.  Next to the name of each experiment is the figure in the ICDE-17 paper it will produce.
4. From within `cmd`, run `mkdir -p logs/pipeline/xProUni; mkdir -p logs/pipeline_components`
4. Run `cmd/scripts/pipeline/icde17.sh`
5. The results of experiments run are collected in the HDF5 file `xProUni/eval/result.h5`.