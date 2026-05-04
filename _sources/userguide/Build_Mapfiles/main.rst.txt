.. _ref_chapter_build_mapfiles:

How to buid the mapfiles?
=========================

Principle
---------

Mapfiles creaction is the first step towards ESGF publication. It consists in building the DRS tree, moving the NetCDF data files there and generating the mapfiles. There is one mapfile per :term:`dataset`; each mapfile lists the NetCDF files making the dataset. Mapfile generation is ensured by the ``esgprep`` suite developped by G. Levavasseur (IPSL) for the ESG Federation. Mapfiles are also stored in the DRS tree.

2 disk partitions on ``scylla`` were specially created by CSG[1]_ to host data (NetCDF files) and mapfiles under the DRS tree structure:


.. [1] Thanks to Gerard Dejean!

* for data:   ``/data/ESGF-CMIP6/data`` 
* for mapfiles: ``/data/ESGF-CMIP6/mapfiles``
  
 Theses disk spaces are NFS mounted (read only) at Meteo-France on the ESGF data-node  hosted at CNRM ``esg1.umr-cnrm.fr``[2]_  and visible from there respectively as:


.. [2] Thanks to Eric Gerbier and CSG team!

* /data/cerfacs/CMIP6
* /mapfiles/cerfacs/CMIP6
  

Thus the NetCDF data files and mapfiles are stored at Cerfacs, on scylla dedicated disk spaces. Once's published (cf :ref:`ref_chapter_esgf_publish`), the data files are made available via ESGF Portal, exposed though the ``esg1.umr-cnrm.fr`` data-node.


Prerequisits
------------

* The (MIP,model) couples for which we want to published must have been declared at the data Citation Service (DKRZ). This has been done at Cerfacs on June 2019 for the CNRM-CERFACS models and the MIPs HighResMIP, DCPP and PAMIP. 

* The ``esgprep`` python package must have been installed and configured (with Python 2.7). This has been done on February 2019 on ``moine@scylla``. For more details see ``CommentJaiFaitCaMoi.txt`` under source directory *$HOME/CMIP6/ToolBox_cmip6/Build_Mapfiles* or the `offical ESGPREP documentation <https://github.com/ESGF/esgf-prepare/tree/master/docs>`_

* The data files to map must be in a repository named ``TO_MAP``

.. tip::

	We recommmend to use the tool ToolBox_cmip6/Data_Moving/dispatch_validate_<MIP>.sh  in order to sort data, put aside the wrong ones and move the ones to map into TO_MAP subdirectory.

.. caution::

	Before building the mapfile for a given dataset, this dataset must be complete (no missing NetCDF files)


Running
-------

Sources are under ``$HOME/CMIP6/ToolBox_cmip6/Build_Mapfiles``. The high level script is ``job_mapfiles`` which calls ``prep_cmip6.sh``, the main script. 

.. important::

	You must be logged on ``scylla`` and prompted in the ``Build_Mapfiles`` source directory to build the mapfiles.

.. code-block:: shell-session
 
    $ ssh scylla
    $ cd $HOME/CMIP6/ToolBox_cmip6/Build_Mapfiles


A help is available with the ``-h`` option:

.. code-block:: shell-session
 
    $ ssh scylla
    $ cd $HOME/CMIP6/ToolBox_cmip6/Build_Mapfiles
	$ ./job_mapfiles  -h
	----------------------------------------------------------------------------------------------------------------------------------------------------------
	usage ./job_mapfiles  -s [SIMULATION, mandatory]  -g [GROUP, mandatory]  -e [EXCLUDED_FILE] -n [NB_NODES] -p [NB_PROCS] -t [CPU_TIME] -q [QUERY_MODE] -d [DRY_RUN]    
	          -r [RESUME_STEP] -f [FILTER_STEP4]
	----------------------------------------------------------------------------------------------------------------------------------------------------------
	* -s [SIMULATION]        : Simulation name, e.g. CNRM-CM6-1_dcppC-ipv-pos_r24i1p1f2
	* -g [GROUP]             : Group name, e.g. CMIP6/DCPP-C/IPV
	* -e [EXCLUDED_FILE]     : File containing the list of patterns to exclude from ESGF publication
	                         : Since TO_MAP dataBase shape, routinely excluded variables are stored in TO_CURE, NOT_YET_ON_ESGF,... directories, thus not candidate to publication
	                         : Nevertheless, this option is still usefull to process publication in several rounds (ex. montlhy first, then daily...)
	* -n [NB_NODES]          : Number of nodes (default value is 1)
	* -p [NB_PROCS]          : Number of processors (default value is 8)
	* -t [CPU_TIME]          : CPU time, e.g. 00:30:00 (default value is 59 min)
	* -q [QUERY_MODE]        : Query mode asking for confirmation (values: 'on'/'off', default is 'on')
	* -d [DRY_RUN]           : Do not launch mapfile building process; only grenerate the sbatch jobs
	* -r [RESUME_STEP]       : esgprep step to resume (possibly several consecutive among 1 2 3 4, e.g. 34)
	* -f [FILTER_STEP4]      : filter patern for which you want to resume step 4=esgmapfile, assuming steps 1 to 3 went well
	                         : *** CAUTION *** if several log.stage1.traite exist, then rename manually with .OLD  extension the one(s) you don't want to be considered
	-----------------------------------------------------------------------------------------------------------------------------------------------------------

Let's take an example:  we want to build mapfiles for the 1rst of pdSST-pdSIC PAMIP experiment stored on scylla. The *input data directory* containing the NetCDF files to map is:

.. code-block:: text
	
	/data/scratch/globc/dcom/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2/TO_MAP

The command to pass is:

.. code-block:: shell-session

	$ ./job_mapfiles -s CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2  -g CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC -q "off" -t 04:00:00
	-----------------------------------------------------------------------------------------------------------------------------------------------
	Ready to run a MapFiles job
	-----------------------------------------------------------------------------------------------------------------------------------------------
	Input data directory     : /data/scratch/globc/dcom/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2/TO_MAP
	Excluded file            : 
	Log directory            : /data/scratch/globc/moine/workdir/build_mapfiles/log/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2
	--------------------------
	Job                      : /data/scratch/globc/moine/workdir/build_mapfiles/job//job_mapfiles_CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2
	CPU time                 : 04:00:00
	Nb nodes                 : 1
	Nb procs                 : 8
	Dry run? (1:yes, 0:no)   : 0
	Resume step (if any)     : 
	Only resume step 4 (esgmapfile) for pattern : 
	-----------------------------------------------------------------------------------------------------------------------------------------------
	-----------------------------------------------------------------------------------------------------------------------------------------------
	Submitted batch job 10287

The job is launched in batch mode:

.. code-block:: shell-session

	$ squeue -u $USER
     JOBID PARTITION    NAME     USER STA    TIME TIME_LIMI NODE PRIORITY NODELIST(REASON) START_TIME
     10306      prod job_map    moine RUN    0:04   4:00:00    1 1249 gsa2 2021-01-05T11:49:44

The different steps executed
++++++++++++++++++++++++++++

1. ``esgdrs list``:
2. ``esgdrs tree``:
3. ``esgdrs upgrade``:
4. ``esgmapfile make``:
   
.. todo::

	Doc: a sentence to describe each of the 4 steps
   
Each one has his own log file (``esgdrs-\*.log.stage1``, ``esgdrs-*.log.stage2``, ``esgdrs-*.log.stage3``, ``esgmapfile-*.log.stage4``) under the log directory. There is as many ``esgmapfile-*.log.stage4`` as mapfiles (i.e. one per dataset).

The DRS ``<version>`` facet is automatically set to the current date the first time the publication is started for a given input repository (in our case one per simulation). this version info is stored in the ``go_pub`` file that is created in the input directory.

.. note::

	Checksums are disabled in prep_cmip6.sh code: *esgdrs* is called with ``--no-checksum`` (this is officially not recommended, but if we are confident in our data file system, them it is a good way to save computing time, checksums being CPU-consumming).


Checking if sucessful
+++++++++++++++++++++

Once building mapfiles process finished, the 2 ``ESGF-CMIP6`` spaces, ``data/`` and ``mapfile/`` on scylla are feeded: 

.. code-block:: shell-session

	$ cd /data/ESGF-CMIP6/mapfile/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r1i1p1f2
	$ ls -d */*
	6hrPlev/pr       AERmon/toz    Amon/pr      Amon/rsdscs   Amon/tauu  day/hfss        day/uas           Emon/intuaw      fx/areacellr  LImon/snw          Lmon/mrsos
	6hrPlev/psl      AERmon/ztp    Amon/prc     Amon/rsdt     Amon/tauv  day/huss        day/vas           Emon/intvadse    fx/mrsofc     Lmon/baresoilFrac  Lmon/npp
	6hrPlev/tas      Amon/clivi    Amon/prsn    Amon/rsus     Amon/ts    day/mrso        Eday/rivo         Emon/intvaw      fx/orog       Lmon/c3PftFrac     Lmon/prveg
	6hrPlev/uas      Amon/clt      Amon/prw     Amon/rsuscs   Amon/ua    day/pr          Eday/ta850        Emon/mrtws       fx/rootd      Lmon/c4PftFrac     Lmon/ra
	6hrPlev/vas      Amon/clwvi    Amon/ps      Amon/rsut     Amon/uas   day/psl         Eday/ts           Emon/nwdFracLut  fx/sftgif     Lmon/cropFrac      Lmon/rh
	6hrPlev/zg1000   Amon/evspsbl  Amon/psl     Amon/rsutcs   Amon/va    day/rlut        Efx/sftgrf        Emon/orog        fx/sftlf      Lmon/gpp           Lmon/treeFrac
	AERday/zg500     Amon/hfls     Amon/rlds    Amon/sbl      Amon/vas   day/rsds        Emon/cropFracC3   Emon/rls         fx/zfull      Lmon/grassFrac     Lmon/tsl
	AERmon/ptp       Amon/hfss     Amon/rldscs  Amon/sfcWind  Amon/wap   day/sfcWindmax  Emon/cropFracC4   Emon/rss         LImon/lwsnl   Lmon/lai           SIday/siconca
	AERmon/rlutaf    Amon/hur      Amon/rlus    Amon/ta       Amon/zg    day/snc         Emon/evspsblpot   Emon/sfcWindmax  LImon/sftgif  Lmon/mrfso         SImon/siconca
	AERmon/rlutcsaf  Amon/hurs     Amon/rlut    Amon/tas      CFday/ps   day/tas         Emon/grassFracC3  Emon/vegFrac     LImon/sftgrf  Lmon/mrro
	AERmon/rsutaf    Amon/hus      Amon/rlutcs  Amon/tasmax   day/clt    day/tasmax      Emon/grassFracC4  Emon/wtd         LImon/snc     Lmon/mrros
	AERmon/rsutcsaf  Amon/huss     Amon/rsds    Amon/tasmin   day/hfls   day/tasmin      Emon/intuadse     fx/areacella     LImon/snd     Lmon/mrso

.. code-block:: shell-session

	$cd  /data/ESGF-CMIP6/data/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r1i1p1f2
	$ ls -d */*
	6hrPlev/pr       AERmon/toz    Amon/pr      Amon/rsdscs   Amon/tauu  day/hfss        day/uas           Emon/intuaw      fx/areacellr  LImon/snw          Lmon/mrsos
	6hrPlev/psl      AERmon/ztp    Amon/prc     Amon/rsdt     Amon/tauv  day/huss        day/vas           Emon/intvadse    fx/mrsofc     Lmon/baresoilFrac  Lmon/npp
	6hrPlev/tas      Amon/clivi    Amon/prsn    Amon/rsus     Amon/ts    day/mrso        Eday/rivo         Emon/intvaw      fx/orog       Lmon/c3PftFrac     Lmon/prveg
	6hrPlev/uas      Amon/clt      Amon/prw     Amon/rsuscs   Amon/ua    day/pr          Eday/ta850        Emon/mrtws       fx/rootd      Lmon/c4PftFrac     Lmon/ra
	6hrPlev/vas      Amon/clwvi    Amon/ps      Amon/rsut     Amon/uas   day/psl         Eday/ts           Emon/nwdFracLut  fx/sftgif     Lmon/cropFrac      Lmon/rh
	6hrPlev/zg1000   Amon/evspsbl  Amon/psl     Amon/rsutcs   Amon/va    day/rlut        Efx/sftgrf        Emon/orog        fx/sftlf      Lmon/gpp           Lmon/treeFrac
	AERday/zg500     Amon/hfls     Amon/rlds    Amon/sbl      Amon/vas   day/rsds        Emon/cropFracC3   Emon/rls         fx/zfull      Lmon/grassFrac     Lmon/tsl
	AERmon/ptp       Amon/hfss     Amon/rldscs  Amon/sfcWind  Amon/wap   day/sfcWindmax  Emon/cropFracC4   Emon/rss         LImon/lwsnl   Lmon/lai           SIday/siconca
	AERmon/rlutaf    Amon/hur      Amon/rlus    Amon/ta       Amon/zg    day/snc         Emon/evspsblpot   Emon/sfcWindmax  LImon/sftgif  Lmon/mrfso         SImon/siconca
	AERmon/rlutcsaf  Amon/hurs     Amon/rlut    Amon/tas      CFday/ps   day/tas         Emon/grassFracC3  Emon/vegFrac     LImon/sftgrf  Lmon/mrro
	AERmon/rsutaf    Amon/hus      Amon/rlutcs  Amon/tasmax   day/clt    day/tasmax      Emon/grassFracC4  Emon/wtd         LImon/snc     Lmon/mrros
	AERmon/rsutcsaf  Amon/huss     Amon/rsds    Amon/tasmin   day/hfls   day/tasmin      Emon/intuadse     fx/areacella     LImon/snd     Lmon/mrso

To make sure that everything went well, you can perform the 4 following checks.

* Each of the ``.log.stage1[2,3]`` ends with the 2 lines:

.. code-block:: shell-session

    $ cd /data/scratch/globc/moine/workdir/build_mapfiles/log/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2
    $ tail -n 2 *log.stage.1
	Number of file(s) scanned: 129
	Number of error(s): 0
	$ tail -n 2 *log.stage.2
	Number of file(s) scanned: 129
	Number of error(s): 0
	$ tail -n 2 *log.stage.3
	Number of file(s) scanned: 129
	Number of error(s): 0

* ``code retour 1`` must not appear in ``.out`` file:

.. code-block:: shell-session

	$ cd /data/scratch/globc/moine/workdir/build_mapfiles/log/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2
	$ grep "code retour 1" job_mapfiles_CNRM-CM6-1_pdSST-pdSIC_r1i1p1f2.out


* When counting mapfiles and DRS datasets, numbers must be equal:

.. code-block:: shell-session

	$ cd /data/ESGF-CMIP6/mapfile/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r1i1p1f2 
	$ find . -name "*.map" |wc -l
	129

.. code-block:: shell-session

	$ cd /data/ESGF-CMIP6/data/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r1i1p1f2
	$ --> ls -1d */* |wc -l
	129


.. note::

	In the example taken, the number of file(s) scanned is equal to the number of mapfiles/datasets because we only have one file per dataset but we could have several, thus a higher number of files scanned than mapfiles/datasets


What to to in case of failure?
++++++++++++++++++++++++++++++

You may encounter some errors at some step of the proces, for example:


.. code-block:: shell-session

	$cd /data/scratch/globc/moine/workdir/build_mapfiles/log/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r39i1p1f2
	$ grep "code retour 1" job_mapfiles_*.out
	drs upgrade code retour 1
	mapfile code retour 1

which means that it failed since steps 3:

.. code-block:: shell-session

	==> esgdrs-20210106-145501.log.stage3 <==
	:: COMMAND :: /data/home/globc/moine/.local/bin/esgdrs upgrade -i /data/home/globc/moine/esg/config --project cmip6 -l /data/scratch/globc/moine/workdir/build_mapfiles/log/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r39i1p1f2 --no-color --no-checksum --version 20210106 /data/scratch/globc/dcom/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/CNRM-CM6-1_pdSST-pdSIC_r39i1p1f2/TO_MAP --root /data/ESGF-CMIP6/data
	:: WARNING :: Checksumming disabled, DRS breach could occur -- Incoming files are all supposed to be different from latest version if exists --It is highly recommend to activate checksumming processes.
	:: WARNING :: Skip incoming files scan (use "--rescan" to force it) -- Using cached DRS tree from /tmp/DRSTree_moine.pkl
	Number of file(s) scanned: 0
	Number of error(s): 0

And no mapfile was generated:

.. code-block:: shell-session

	$ cd /data/ESGF-CMIP6/mapfile/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r39i1p1f2
	$ find . -name "*.map" |wc -l
	0

The proper way to do is to resume only steps 3 and 4 using the ``-r`` and ``-f`` option:

.. code-block:: shell-session

	$ ./job_mapfiles -s CNRM-CM6-1_pdSST-pdSIC_r39i1p1f2  -g CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC -q "off" -t 04:00:00 -r 34 -f "/"

.. todo::

	Test: l'option ``-r34 -f "/"`` n'a pas marché ("pas de fichier log trouve") et j'ai relancé le process from scratch. Si on ne met pas l'option  ``-f "/"`` alors "pas de fichier stage1 trouve"



