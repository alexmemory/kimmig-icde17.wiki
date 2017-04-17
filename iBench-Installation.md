[iBench](http://dblab.cs.toronto.edu/project/iBench/) is an integration benchmark.  We use it to generate mapping scenarios.

# iBench

1. Clone [iBench](https://bitbucket.org/alex_memory/ibench) (slightly modified from the standard version)
2. `ant mvn-install`

# Perm

1. Install [Perm](https://github.com/IITDBGroup/perm).  
2. Follow the instructions to create a database in Perm, with one modification: Instead of creating one `test` database, create ten databases named `scratch00` through `scratch09`.  Multiple databases are needed to run experiment scenarios is parallel.

*Troubleshooting:* To avoid errors with indexes in Postgres, you may need to modify the `configure` command during installation as follows: `./configure --with-libxml --with-libxslt CFLAGS="-fno-aggressive-loop-optimizations"`
 