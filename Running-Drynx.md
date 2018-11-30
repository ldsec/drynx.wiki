# Running Drynx

Drynx can be split in different running instances. The _**protocols**_ specify individual elements/building blocks that compose our software tool and can be tested independently. The _**services**_ are the assembly of the different protocols into something that can provide different functionalities. The _**simulations**_ enable the simulation of each of our services or protocols under specific settings.  

For more information on how to run a protocol/service/simulation/app please refer to [cothority_template](https://github.com/dedis/cothority_template). 

## Simulations

We can run Drynx simulations in three different platforms: localhost (local machine), in [deterlab](https://www.isi.deterlab.net/index.php3) (a state-of-the-art scientific computing facility) and [ICCluster](http://install.iccluster.epfl.ch/Portal/) (an infrastructure that offers computing and storage services to EPFL researchers). Please refer to `github.com/lca1/unlynx/simul/platform` for all the information you need about how to execute the simulations in each of the platforms (*it works exactly the same as in UnLynx*). We provide a brief example on how to run the simulations in your local machine.

For each simulation we have to specify its configuration parameters using the correspondent _.toml_ file. Check `github.com/lca1/drynx/simul/runfiles` for examples. 

> e.g., the file drynx.toml_ allows the configuration of different simulation setting(s) for the drynx protocol. 

If `TIME` (`github.com/lca1/unlynx/lib/constants.go`) is enabled you can check the time measurements for the computation by looking at the correspondent _.csv_ file in `github.com/lca1/drynx/simul/test_data`.

To ease out the task of parsing the time measurements you can simply run `github.com/lca1/drynx/simul/test_data/time_data/parse_time_data_test.go` after setting up the constants `filename_read`, `filename_write`, `filename_toml`.

### Localhost
```bash
cd $GOPATH/src/lca1/drynx/simul
go build -tags VARTIME		
./simul runfiles/drynx.toml
```