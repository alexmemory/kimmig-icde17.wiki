Download, configure and run the iBench experiments.
1. Download and uncompress [xProUni.tgz](https://linqs-data.soe.ucsc.edu/project/cmd/xProUni.tgz).
1. Edit `cmd/config/pipeline/xProUni.yaml`:
  * Set `pipelines_dir` to the directory now containing `xProUni`
  * Set `user` under `permdbms` to the user name you chose when installing Perm.
1. Edit `lfile` in `cmd/scripts/pipeline/xProUni.sh` to where you want log files to be written.
1. Run `cmd/scripts/pipeline/xProUni.sh`
