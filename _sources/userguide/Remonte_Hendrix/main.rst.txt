How to download data from hendrix?
==================================

Principle
---------

``Remonte_Hendrix``  is a set of shell scripts used at Cerfacs to transfer data (CNRM-CM6/ESM2 model output) from Meteo-France HCP archive (``hendrix``) to Cerfacs storages (``nemo`` or ``scylla`` scratch spaces). 

* It is designed to transfer large amount of data, possibly in parallel

* Data downloaded correspond to a user wish list (possibly all data)

Given that connexion to hendrix is only possible through the FTP protocol (without any smart FTP like GridFTP installed on hendrix side), Remonte_Hendrix mimics some functionalities of the classical ssh transfer protocols like ``rsync``:

	* when transfer is interrupted (*alt. finished*) and restarted (*alt. extended*), it only transfers the files that are missing on the target side (i.e. at Cerfacs)
	* it detects, shelves, and automatically reloads corrupted files
	* if transferring data from a simulation that is not yet finished, end date of a given file name may change with time (in case of append writting); an option enables to remove local remaining files that do not longer exist on hendrix

2 modes are available for data download from hendrix:

-  :ref:`ref_section_remonte_hendrix_man_mode` (one command per task)
-  :ref:`ref_section_remonte_hendrix_pool_mode` (a list of transfer tasks is build and regularly consumed until depletion by an automate) 


Prerequisits
------------

Data on hendrix (NetCDF files) are supposed to be stored under a leaf directory named ``iox/output/`` (source directory)

Data are primarily received in a subdirectory named ``ARRIVING`` that is a subdirectory of the target directory you will specify to the script. 

.. caution::
	If you are about to complete a data archive (target directory) that was not generated with this script (or with an old version of this latter), you have to create manually the ``ARRIVING`` subdirectory and move there the already present netCDF files one folder above.


Connect to scylla (*alt. nemo*) transfer node ``scylla-ftp[1-2]`` (*alt.* ``nemoglobc[1-4]``) switch to Remonte_Hendrix source directory. Example bellow on ``scylla-ftp1``:

.. code-block:: shell-session
	
	$ ssh scylla-ftp1
	$ cd $HOME/CMIP6/ToolBox_cmip6/Remonte_Hendrix

Assuming that you installed the ``ToolBox_cmip6`` sources under ``$HOME/CMIP6``.


.. _ref_section_remonte_hendrix_man_mode:

Manual mode
-----------

.. todo::

	Doc: a sentence to tell what manual mode is

This mode is recommended:
	* To get familiar with the tool, understand how it works and test it works correctly
	* To use when you have data from few simulations to download

Advantage: 
	* User *can* supervise the process (f.e.: can customize the “answers” cf. infra)

Disadvantage:
	* User *must* supervise the process (check if running or not, relaunch when interrupted,...)
	  
Allowed command line options are described when invoking the help:

.. code-block:: shell-session
	
	$ ./remonte_hendrix -h
	---------------------------------------------------------------------------------------------------------------------------------------------
	usage ./remonte_hendrix  -b -s [SIMULATION, mandatory] -e [EXPERIMENT] -g [GROUP, mandatory], -d [DECADE, mandatory if not -l option] -v [VARIABLE] -t [TABLE] 
	                         -i [IGNORED_PATTERNS] -l [LIST_OF_VARTAB] -m [MULTIPLE_FILES] -a [ACCOUNT] -f [FILE_FORMAT] -o [OUTPUT_DIR] 
	                         -x [COMMAND_ON_CERFACS_LIST] -p [POSTPRO]
	---------------------------------------------------------------------------------------------------------------------------------------------
	* -b                    : Batch launch mode to redirect standard outputs (stdout and stderr) in the log file
	* -s [SIMULATION]       : Simulation name, both local at cerfacs *AND* remote on hendrix *IF* EXPERIMENT is not provided
	                        : If you want to have a local name different from the remote one, then use EXPERIMENT
	* -e [EXPERIMENT]       : Remote simulation name on hendrix
	* -g [GROUP]            : Group name, both local at cerfacs *AND* remote on hendrix
	* -d [DECADE]           : The decade to dowload on 3 digits, e.g. 195
	                        : Mandatory only if LIST_OF_VARTAB or MULTILE_FILES is not provided
	* -v [VARIABLE]         : If you want to download only one variable, e.g. tas
	* -t [TABLE]            : If you want to download only the variables of a given table, e.g. Omon, *mon
	                        : You can use a pattern to filter in several tables e.g.'*mon*' will download Amon, Omon, LImon, etc.
	                        : Can be used jointly with VARIABLE to restrict the download to only one variable of one table
	* -i [IGNORED_PATTERNS] : To filter out one or several given pattern(s) of file names, e.g. '_Prim*_' or '_None _HOM' 
	* -l [LIST_OF_VARTAB]   : If you want to download only the files matching a list of var_tbl patterns provide them in an external file
	                        : Provide only the file <prefix>; the file is expected in local input/ directory and named <prefix>_list.txt
	                        : You can  also write a pattern in this external file, e.g. tas_*, *_*mon, *_*
	                        : This option is not compatible with VARIABLE and TABLE options, nor with MULTIPLE_FILES
	* -m [MULTIPLE_FILES]   : If you want to download a list od identified files provide them in an external file
	                        : Provide only the file <prefix>; the file is expected in local input/ directory and named <prefix>_list.txt
	                        : This option is not compatible with VARIABLE and TABLE options, nor with LIST_OF_VARTAB
	* -a [ACCOUNT]          : Hendrix acount on which the simulation is stored, e.g. cgie005
	* -f [FILE_FORMAT]      : If data is in a special format; for now only special 'CREG' supported e.g. CREG25_02_1m_grid_U_uos_grid_U_1995-1999.nc
	                        : The default is CMIP6 format e.g. tas_Amon_CNRM-CM6-1_highresSST-present_r21i1p1f2_gr_195001-201412.nc
	* -o [OUTPUT_DIR]       : To let you choice the local root directory where to store the downloaded data
	                        : Default root directory is /scratch/globc/dcom on nemo and /data/scratch/globc/dcom on scylla
	---------------------------------------------------------------------------------------------------------------------------------------------
	                                               - FOLLOWING OPTIONS ARE FOR EXPERT USAGE ONLY -                                               
	* -x [COMMAND_ON_CERFACS_LIST] : set the command to pass on list_cerfacs before comparing to list_hendrix, e.g. 'sed -i -e 's/f2_/f1_/g'' 
	* -p [POSTPRO_ARGS]     : set the postprocessing (fix_forcing_index) extra arguments, e.g. '-f 2 -o r1i1p1f1 -n r1i1p1f2 -p r1i1p1f2' 
	---------------------------------------------------------------------------------------------------------------------------------------------
	 At execution, data will be downloaded from SOURCE to TARGET directory:
	 SOURCE (on hendrix): > ~ACCOUNT/GROUP/SIMULATION/iox/output (if EXPERIMENT not provided)
	                    : > ~ACCOUNT/GROUP/EXPERIMENT/iox/output (if EXPERIMENT is provided)
	 TARGET (at cerfacs): > /scratch/globc/dcom/GROUP/SIMULATION (default on nemoglobc4)
	                    : > /data/scratch/globc/dcom/GROUP/SIMULATION (default on scylla-ftp1 and scylla-ftp2)
	                    : > OUTPUT_DIR/SIMULATION (if OUTPUT_DIR is provided)
	 !!! CAUTION !!!    : If working with -d option, you can run several jobs for different decades at the same time for a given simulation. 
	 !!! CAUTION !!!    : If working with -l option, you must run only one job at the same time for a given simulation. 
	 !!! CAUTION !!!    : If working with -l option, -v, -t and -i options are not used, the whole list is treated. 
	---------------------------------------------------------------------------------------------------------------------------------------------

.. caution::
	The -d [DECADE] option is depreciated, prefer the use of -l [LIST_OF_VARTAB]

.. note::

	-s [SIMULATION], -g [GROUP] and -a [ACCOUNT] are mandatory arguments 
	
	-l [LIST_OF_VARTAB] (also called “wish-list”) and -o [OUTPUT_DIR] are recommended

But don’t take the risk of headaches right now with this, let’s take a simple example to see how it works...


Manual mode: short tutorial
+++++++++++++++++++++++++++

.. toctree:: 
	:maxdepth: 1

	Manual mode example <man_example.rst>


.. _ref_section_remonte_hendrix_pool_mode:

Pool mode
---------

.. todo::

	Doc: a sentence to tell what pool mode is

This mode is Recommended :
	* When you have data to download from a large number of simulations
	* Even with different wish lists each (in such case use “append in the pool”, cf. infra)

Advantage: 
	* User can forget about the supervision of its processes (apart from one point, see “Caution” bellow). The supervision is continuously running until the list of the pool is entirely treated.
	* It enables to run several jobs in parallel (12 by default)

Disadvantage:
	* From my point of view none… Provided that user have checked at the beginning that it does what he expects...

.. caution::
	An up to now unresolved issue is that the automatic supervision can sometimes “think” the download process for a given simulation is currently running, whereas it is not and dot not relaunch as expected (a manual curation tip is given infra)


Pool mode: short tutorial
+++++++++++++++++++++++++

.. toctree::
	:maxdepth: 1

	Pool mode example <pool_example.rst>

	  









