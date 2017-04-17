Download, configure and run the iBench experiments.
1. Download and uncompress [xProUni.tgz](https://linqs-data.soe.ucsc.edu/project/cmd/xProUni.tgz).
2. Edit `cmd/config/pipeline/xProUni.yaml`:
  * Set `pipelines_dir` to the directory now containing `xProUni`
  * Set `user` under `permdbms` to the user name you chose when installing Perm.
3. Edit `lfile` in `cmd/scripts/pipeline/xProUni.sh` to where you want log files to be written.
4. Run `cmd/scripts/pipeline/xProUni.sh`

The configuration file `cmd/config/pipeline/xProUni.yaml` determines which experiments will run.  The experiments used in the paper are `corTgtDev02JnFx2` (Fig. 4), `noncerErrUneCorDev02JnFx2Tgt` (Fig. 5), `scalDev02JnFx2` (Fig. 6a), `larSch000001` through `larSch000010` (Fig. 6b),  `relReuDev02JnFx2ReuSrc` (Fig. 6c).