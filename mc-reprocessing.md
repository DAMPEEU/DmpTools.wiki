# Before we start
This is technical DAMPE documentation. Unless you are part of the collaboration, this will not mean anything to you.

# Content
This is the help for the use of the mc_reprocess module in the DmpTools package. The aim is to facilitate a very simplified job submission scheme for the sole purpose of being able to quickly reprocess existing MC-simu data. It connects to the crawler by using text files which contain the input files (supporting both local access and xrootd access).

# Prerequisites
The script has only been tested with slurm on the baobab cluster at UniGe. Anything else probably requires adaptation. According to the simulation procedure, **simu**-files contain the MC-truth information as well as the Geant4 step collections. The script to run reprocessing is part of the framework (since v. 5.4.0) and is called `JobOption_MC_DigiReco_Prod.py`. Also, the system has only been tested with the cvmfs software installation, documented  [here](https://twiki.cern.ch/twiki/bin/viewauth/DAMPE/DAMPE-EUCVMFSSetup)

# JobOption_MC_DigiReco
The script runs the chain whereupon **simu** files are processed via **Digi**tization followed by **Reco**nstruction. The former is very fast, while the latter takes some more time. As a result we decided to not keep **digi** files around and only save **simu** and **reco** files. In the past, both steps were separated job scripts. The JobOption_MC_DigiReco script remedies this. However, as input it requires a '''<input> <output>''' list of the files being processed. Don't worry if your job crashes - only **verified** files are copied to the final output directory. If run multiple times, the script by default overwrites existing output files.

# mc_reprocess module
The module facilitates the easy write up and dispatch of job (arrays) with slurm that take care of checking that files are not being overwritten. This makes reprocessing very fast & extremely painless. 

# An example
We want to reprocess **allHe-v5r4p0_10TeV_100TeV** with `v6r0p0` (`DmpSoftware-6-0-0`) of the DAMPE framework. For this we connect to baobab, and traverse to our working directory; This folder will eventually contain only the config.yaml file and the directory that stores job files, output & error files (labeled cycle_1). A sample yaml file is found in the code. Below is a more explicit example:

     # can also be a list
     inputloc : ['/dampe/data3/users/public/crawler/txt/v6/allHe-v5r4p0_10TeV_100TeV.txt']
     outputdir: /dampe/data3/XROOTD_DIR/MC/reco/v6r0p0
     DMPSWSYS: /cvmfs/dampe.cern.ch/rhel6-64/opt/releases/DmpSoftware-6-0-0
     tag: v6r0p0
     workdir:   /home/zimmers/mc_repro/
     scratch_dir: /home/zimmers/scratch/
     files_per_job : 25
     max_jobs : 1000
     log_level : ERROR
     # a little less than 12 hours.
     time_per_job  : 43000
     mem_per_job   : 8G
     sleep_cycle   : 6:00:00

You can ignore the `sleep_cycle`. This was in the past to run this code in daemon mode. This could be implemented in the future; but really, you just dispatch say, 10k jobs and come back the next day. `log_level` maps to the DmpSoftware log level. Anything above ERROR produces excessively long log files. `files_per_job` should be adjusted according to the `time_per_job` requirement. All data is written automatically in the `scratch_dir`, whereas job-scripts, output & error files are stored in the `workdir`. The `tag` is important in order to match the correct name of the output file. `inputloc` is typically a list, but is processed using the python `glob` module, so it understands wildcards.

Once done, you simply dispatch the job with:

     python ~/soft/DmpTools/mc_reprocess/submit.py config.yaml

... and watch the magic happen. Note that the script will dispatch all jobs at once, but make sure that the maximum number of running jobs is what you specified in the yaml, using the `max_jobs` tag. If you encounter errors in the batch submission, this is likely due to too many jobs being submitted at once. Try a) to increase the number of files per job and b) limit the number of input files to be processed.