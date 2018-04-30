# Build Instructions
assuming you are working inside a new directory (on e.g. a new computer), first retrieve the code from upstream 
```
git clone https://github.com/DAMPEEU/DmpTools.git
cd DmpTools/HE_skimmer
```
From now on, let's assume you are running in this directory, in the `parameters.txt` this is defined as _exec_location_

``IMPORTANT: note that depending on the batch submission engine, you may need to ensure that the *exec_location* is accessible by your batch system (e.g. on slurm, each node needs to be able to write the output/error file to a global storage engine, such as /beegfs)``

To build the skimmer directory, infrastructure, etc., you need to make sure that the following values in `parameters.txt` are set correctly, see below for an example:
```
### DAMPE softeare realease and installation path
dampe_sw_release        DmpSoftware-5-4-2
dampe_sw_path           /cvmfs/dampe.cern.ch/rhel6-64/opt/releases/
-----------------------------------------------------------------------------
### ROOT
root_sw_path            /cvmfs/dampe.cern.ch/rhel6-64/opt/externals/root/latest/
```

Once set, call `cd code; ./build.bash`
```
[dampe_prod@gridvm7 HE_skimmer]$ cd code; ./build.bash

>>>> Execute build.bash


which gcc /cvmfs/dampe.cern.ch/centos7/opt/rh/devtoolset-4/root/usr/bin/gcc
which g++ /cvmfs/dampe.cern.ch/centos7/opt/rh/devtoolset-4/root/usr/bin/g++
which ld /usr/bin/ld

Use /cvmfs/dampe.cern.ch/centos7/opt/DMPSW/
Use DmpSoftware-6-0-0

Use /cvmfs/dampe.cern.ch/centos7/opt/root-5-34-36

creating directories
mkdir: created directory ‘lib’
mkdir: created directory ‘bin’
mkdir: created directory ‘../code/scripts/plots’
compiling ./app/main.cc
g++  -g -Wall -fPIC -Wno-deprecated -ggdb -Wno-reorder -Wno-return-type -Wno-unused-but-set-variable -pthread -std=c++1y -Wno-deprecated-declarations -m64 -I/cvmfs/dampe.cern.ch/centos7/opt/root-5-34-36/include -Iincludes -I/cvmfs/dampe.cern.ch/centos7/opt/DMPSW//DmpSoftware-6-0-0/include -L/cvmfs/dampe.cern.ch/centos7/opt/root-5-34-36/lib -lCore -lCint -lRIO -lNet -lHist -lGraf -lGraf3d -lGpad -lTree -lRint -lPostscript -lMatrix -lPhysics -lMathCore -lThread -pthread -lm -ldl -rdynamic  -L/cvmfs/dampe.cern.ch/centos7/opt/DMPSW//DmpSoftware-6-0-0/lib -lDmpKernel -lDmpAnls -lDmpAnlsStk -lDmpEventFilter -lDmpEvent -lDmpHex2Root -lDmpRdcStk -lDmpReco -lDmpService -lDmpSimu -lDmpTool -lOrbitTools -lRawDataSplit  -c ./app/main.cc
./app/main.cc: In function ‘int main(int, char**)’:
./app/main.cc:309:16: warning: unused variable ‘Xtr’ [-Wunused-variable]
         double Xtr=sumRms*sumRms*sumRms*sumRms*fracLayer[13]/8000000.;
                ^
compiling and linking main
g++  -g -Wall -fPIC -Wno-deprecated -ggdb -Wno-reorder -Wno-return-type -Wno-unused-but-set-variable -pthread -std=c++1y -Wno-deprecated-declarations -m64 -I/cvmfs/dampe.cern.ch/centos7/opt/root-5-34-36/include -Iincludes -I/cvmfs/dampe.cern.ch/centos7/opt/DMPSW//DmpSoftware-6-0-0/include -L/cvmfs/dampe.cern.ch/centos7/opt/root-5-34-36/lib -lCore -lCint -lRIO -lNet -lHist -lGraf -lGraf3d -lGpad -lTree -lRint -lPostscript -lMatrix -lPhysics -lMathCore -lThread -pthread -lm -ldl -rdynamic  -L/cvmfs/dampe.cern.ch/centos7/opt/DMPSW//DmpSoftware-6-0-0/lib -lDmpKernel -lDmpAnls -lDmpAnlsStk -lDmpEventFilter -lDmpEvent -lDmpHex2Root -lDmpRdcStk -lDmpReco -lDmpService -lDmpSimu -lDmpTool -lOrbitTools -lRawDataSplit  main.o -o main
```

Now, proceed to the next section.

# Run Instructions
It's best to run the skimmer inside a screen terminal as it continuously writes processing information to the screen, which however can be retrieved at any time by checking the `nohup.out` file. In principle, there's 3 main commands:
```
./start  --> start the skimming (will terminate itself once done)
./stop   --> interrupt the skimming (incl. deletion of already submitted jobs)
./check  --> check if code can be built and files are accessible 
```

Control over the skimmer is achieved by modifying the aforementioned `parameters.txt` file, see below:

```
eduroam-10-200-21-39:git zimmer$ cat ~/tmp/parameters.txt
-----------------------------------------------------------------------------
### Location of 2A data files
2A_data_location	/beegfs/dampe/prod/FM/FlightData/releases/PMO_cluster/6.0.0
##/beegfs/dampe/prod/FM/FlightData/2A/
#/beegfs/dampe/prod/FM/FlightData/releases/6.0.0
## fix xrootd ingest first!
-----------------------------------------------------------------------------
### Location of output files, file lists and bookeeping files
output_location		/beegfs/dampe/prod/FM/skim/6.0.0/v2
-----------------------------------------------------------------------------
### Version of the skim
skim_version		v2
-----------------------------------------------------------------------------
### Dates to process
year_start		2016
year_end		2016
month_start		1
month_end		12
day_start		1
day_end			31
-----------------------------------------------------------------------------
### DAMPE softeare realease and installation path
dampe_sw_release	DmpSoftware-6-0-0
dampe_sw_path		/cvmfs/dampe.cern.ch/centos7/opt/DMPSW/
-----------------------------------------------------------------------------
### ROOT
root_sw_path		/cvmfs/dampe.cern.ch/centos7/opt/root-5-34-34
-----------------------------------------------------------------------------
### Time interval within which execution start is sampled
start_execution_delay   60 seconds
-----------------------------------------------------------------------------
### Locaiton of the skimmer executable
exec_location		/beegfs/dampe/prod/UserSpace/dampe_prod/HEskim/code
-----------------------------------------------------------------------------
### Files to process
file_start		1
file_end		-1 # set to -1 to process all available files
max_files		90 # files per day
n_out_streams		7  # number of output streams: 6 energy bins + 1 photon stream
-----------------------------------------------------------------------------
### Events to process
event_start		0
event_end		-1 # set to -1 to process all events
-----------------------------------------------------------------------------
### Cut ID for skimmer
apply_cut		3
-----------------------------------------------------------------------------
### Cluster type:	unige_pbs
#			unige_local
#			pmo_lsf
#			pmo_local
system_type		unige_slurm
-----------------------------------------------------------------------------
### Maximum number of jobs to be submitted at a time
max_n_jobs		200
-----------------------------------------------------------------------------
### Job menagement system cridentials
submit_user		dampe_prod
submit_queue		long
-----------------------------------------------------------------------------
```

If you *modify* the skimmer, e.g. by adding another filter, please note that you need to change these parameters accordingly (such as _n_out_streams). Also note that the first few days of DAQ were significantly more than 90 files. The margins are set to 90+/-20 files to accept as many days as possible during the first pass. 

While _apply_cut_ is a variable that's a left-over of the original author of the code, its value to 3 should be left as is. Below are the different behaviors (refer to Geneva support document of CRE analysis, published later in 2017)
```
 0 : no filter
 1 : passed_bgo_containment_cut
 2 : passed_bgo_containment_cut && passed_maxBarLayer_cut
 3 : same as 2, initially also add Xtr>150 cut, but this is removed.
```
`passed_bgo_containment_cut` : projection of BGO trajectory must be within 280mm from the center in top and bottom layers

`passed_maxBarLayer_cut` : maximum of energy deposition in layers 1,2,3 (starting from 0) must not be on the side bars

Details on the implementation of the _apply_cut_ variable may be found in the `main.cc` file.

# Extending the skimmer
By now, most of the hard-coded values have been removed, so extending the skimmer to additional streams should be straightforward. The main code lives in `code/app/main.cc`. This code is compiled and executed on each compute node. Following how `photon_filter2` is implemented should be sufficient to add additional streams. Change of the overall logic is highly discouraged at this point. Note that the filter uses the [DmpEvent](http://dpnc.unige.ch/dampe/doxygen/trunk/classDmpEvent.html) implementation. 
Particular care should be taken when declaring the the output data streams:

```
TFile* f_out_data_photon2 = new TFile("data_photon2.root","RECREATE"); 
TDirectory* f_out_data_photon2_dir = gDirectory; 
TTree* t_out_data_photon2 = t_in->CloneTree(0); 
TTree* hk_out_data_photon2[n_hk_in]; 
for (int i=0; i<n_hk_in; i++) hk_out_data_photon2[i] = hk_in[i]->CloneTree(0); 
TTree* rm_out_data_photon2 = rm_in->CloneTree(0);
```

as well as the fact that the HK data should be copied to each output file independently:
```
  //@ save all housekeeping data to each output file
    for (int i=0; i<n_hk_in; i++) {
        int n_hk_events = hk_in[i]->GetEntries();
        for(long int event=0; event<n_hk_events; event++){
            hk_in[i]->GetEntry(event);
            hk_out_data_002_010[i]->Fill();
            hk_out_data_010_025[i]->Fill();
            hk_out_data_025_050[i]->Fill();
            hk_out_data_050_100[i]->Fill();
            hk_out_data_100_500[i]->Fill();
            hk_out_data_500_000[i]->Fill();
            hk_out_data_photon[i]->Fill();
            //hk_out_data_photon2[i]->Fill();
        }
    }
```

The logic of pass/fail of the filter is implemented at the end of the event loop
```
if (pass_photon2) { f_out_data_photon2_dir->cd(); t_out_data_photon2->Fill(); }
```

and in the end data is written & files are closed.

```
f_out_data_photon2_dir->cd(); 
t_out_data_photon2->Write(); 
rm_out_data_photon2->Write(); 
TDirectory *hk_out_data_photon2_dir = f_out_data_photon2_dir->mkdir("HousekeepingData"); 
hk_out_data_photon2_dir->cd(); 
for (int i=0; i<n_hk_in; i++) hk_out_data_photon2[i]->Write(); 
f_out_data_photon2->Close();
```

This concludes the extension of the base code of the skimmer. To include an additional file stream, the user still has to modify `scripts/check_skimmed_files.bash` (look for commented lines referring to `#photon2`), as well as `scripts/plot_summary.C` (make sure to include another TH1F for the additional stream!), `scripts/make_summary_plot.bash` which contains a few pointers for an additional stream and *finally* `code/scripts/submit/submit.bash` in which additional streams should be entered.

# Description of files
## /
_PMO_cluster_precache.bash_ - not used, ignore (check with original author)

_check_ - see above

_check_memory_footprint_unige_pbs.bash_ - deprecated

_kill_all_rsync.bash_ - unused?

_monitorSubmission.sh_ - get a one-line summary of running / pending days

_parameters.txt_ - see above

_run.bash_ - the core skimming program that's executed inside e.g. a screen

_start_ / _stop_ - see above

## code
_build.bash_ - used to build folder structure, see above

_run.bash_ - this code is actually what is executed inside a job script, calls the main routine

_mkf_ - template of Makefile, if needed, make changes here rather than in _makefile_

## code/scripts
_check_files.bash_ - counts input files for skimming & checks if they can be opened

_check_skimmed_files.bash_ - assembles skimming statistics (can be called with the `delete` argument to remove bad files on the fly)

_get_file_lists.bash_ - will connect to mass storage and assemble `*.list` files

_get_summary.bash_ - will make summary of skimming

_make_summary_plot.bash_ - creates the big summary table

_plot_summary.C_ - plotting

_read_local_file.C_ - access ROOT file, do not touch.

_setup-externals*.sh_ - copy of standard externals setup, usually a clone from /cvmfs

## code/scripts/submit
_launch.bash_ - code executed to facilitate mass submission to HPC clusters

_*check_jobs.bash_ - check for running jobs

_*kill_jobs.bash_  - instructions to kill associated jobs

_submit.bash_ - assembles HPC job file on the fly (change for additional streams)