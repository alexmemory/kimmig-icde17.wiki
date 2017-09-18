[iBench](http://dblab.cs.toronto.edu/project/iBench/) is an integration benchmark.  We use it to generate mapping scenarios to test CMD.

# iBench

1. Clone [iBench](https://bitbucket.org/alex_memory/ibench) (slightly modified from the standard version)
1. `cd ibench; mkdir bin`
1. `ant mvn-install`

# Perm

1. Install [Perm](https://github.com/IITDBGroup/perm).  
1. Follow the instructions to create a database in Perm, with one modification: Instead of creating one `test` database, create one database named `scratch00`.

*Troubleshooting:* To avoid errors with indexes in Postgres, you may need to modify the `configure` command during installation as follows: `./configure --with-libxml --with-libxslt CFLAGS="-fno-aggressive-loop-optimizations"`.  You may also need to remove Anaconda from your PATH.
 
# macloader

1. Download and uncompress [macloader](https://linqs-data.soe.ucsc.edu/project/cmd/macloader.tgz).
1. Set environment variable `MACLOADER_HOME` to the location of the `macloader` directory.

