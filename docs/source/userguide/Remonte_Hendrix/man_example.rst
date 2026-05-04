remonte_hendrix tutorial-1 : using manual mode
==============================================

*Let’s say we want to download data (netCDF output files) from Aurelien’s ScenarioMIP ssp585 first member.*

His results are stored on hendrix under:

.. code-block:: text

	~linea/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/iox/output

And store them locally on scylla, under : 

.. code-block:: text

	/data/scratch/globc/$USER/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2

In this case, arguments to pass to remonte_hendrix are:

.. code-block:: text

	[ACCOUNT] = linea
	[SIMULATION] = CNRM-CM6-1_ssp585_r1i1p1f2
	[GROUP] = CMIP6/ScenarioMIP
	[OUTPUT_DIR] = /data/scratch/globc/$USER/demo/CMIP6/ScenarioMIP

.. tip::

	The [OUTPUT_DIR] will be automatically created for you, you don't have to care about it.

Now let’s say we want to download ``tas_Amon`` and ``sos_Omon`` from Aurelien’s simulation. To do so, we have to ... 

1. Write a wish-list file
-------------------------
   
.. code-block:: shell-session

    $ cd $HOME/CMIP6/ToolBox_cmip6/Remonte_Hendrix
	$ cat << END > input/aurelien_list.txt
	> tas_Amon
	> sos_Omon
	> END
   
.. important::

   Wish-list file must be stored under the ``input/`` source subdirectory and its name must match the pattern ``<SOMETHING>_list.txt``

.. caution::

   The use of wildcard character '*' is no longer supported is wish-list enumeration

2. Launch remonte_hendrix
-------------------------
   
.. code-block:: shell-session

	$ ./remonte_hendrix -s CNRM-CM6-1_ssp585_r1i1p1f2 -g CMIP6/ScenarioMIP -a linea -o /data/scratch/globc/$USER/demo/CMIP6/ScenarioMIP -l aurelien
	>>> DBG >>> CNRM-CM6-1
	>>> DBG >>>  ssp585
	-----------------------------------------------------------------------------------------------------------------------------------------------
	Ready to get data from Hendrix : ~linea/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/iox/output
	And to copy them at Cerfacs    : /data/scratch/globc/moine/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/ARRIVING
	 
	Log directory is  here    : /data/scratch/globc/moine/workdir/remonte_hendrix/log/CNRM-CM6-1_ssp585_r1i1p1f2
	Working directory is here : /data/scratch/globc/moine/workdir/remonte_hendrix/work/CNRM-CM6-1_ssp585_r1i1p1f2
	 
	Search for pattern : 
	Only get files matching var_table provided in : /data/home/globc/moine/CMIP6/ToolBox_cmip6/Remonte_Hendrix/input/aurelien_list.txt
	But ignores        : 
	Command applied on list_cerfacs  : 
	Postprocessing applied  : 
	-----------------------------------------------------------------------------------------------------------------------------------------------
	 
	>>> DBG >>> interactive mode
	1. OK to go on with that ? (y/n)
	y
	 
	2. Do you want to restore local (cerfacs) not-netcdf files ? (y/n)  -  WARNING: THIS IS A LONG PROCESS !
	n
	3. Do you want to refresh local (cerfacs) list of files ? (y/n)
	y
	4. Do you want to refresh remote (hendrix) list of files ? (y/n)
	y
	5. Do you want to get the size of the remote (hendrix) files ? (y/n) -  WARNING: THIS IS A LONG PROCESS !
	n
	6. Do you want to start to get the complement now ? (y/n)
	y
	7. Do you want to remove excedentary local (cerfacs) files now ? (y/n)
	n
	ls: cannot access ./ARRIVING/*.nc: No such file or directory
	ls: cannot access ./TO_VALIDATE/*.nc: No such file or directory
	/data/scratch/globc/moine/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/TMP_WORK
	+ HOST=hendrix.meteo.fr
	+ PATH='~linea/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/iox/output'
	+ filter='*_*.nc'
	+ OUTLIST=/data/scratch/globc/moine/workdir/remonte_hendrix/work/CNRM-CM6-1_ssp585_r1i1p1f2/list_hendrix_CNRM-CM6-1_ssp585_r1i1p1f2_anytime_FULL.out
	+ /usr/bin/ftp hendrix.meteo.fr
	Trying 137.129.242.2...
	Interactive mode off.
	-------------------------------------------------------------------------------
	anytime : There is 0 not-netcdf files to restore at cerfacs.
	anytime : There is 2 additionnal files to get from hendrix (above included if you aswered yes to question 2).
	Start the transfer for anytime ... 
	anytime : There is 0 files to remove from cerfacs that are no longer on hendrix. 
	-------------------------------------------------------------------------------
	 
	Status before starting the transfer:
	   - nb_files on hendrix : 2
	   - nb_files at cerfacs : 0

What to answer to the 7 questions?
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

- Question 1: ask for confirmation that the information above (what remonte_hendrix is about to do) are exact and that you agree to continue 
- Question 2: depreciated, always answer 'n'
- Question 3: ask for updating the list of files matching with the request (wish-list) that are possibly present locally (at cerfacs)
- Question 4: ask for updating the list of files matching with the request (wish-list) that are present remotely (at hendrix)
- Question 5: depreciated, always answer 'n'
- Question 6: ask to start the download now
- Question 7: generally answer 'n' (only useflul if you previousely downloaded the same wish-list while the simulation was not finished)

Once answered, you can see that the script first query hendrix to identify the data files corresponding to your request (here 2 files found, one for ``tas_Amon``, the other for ``sos_Omon``), compares to what you already have at cerfacs (here 0 files) and get the complement (here the 2 files).

.. tip::
	"dry-run": if not sure, you can start with replying 'n' to Question 6 and have a look at the file containing the list of netCDF files the script is about to get from hendrix by having a look to the work files as explained bellow.


.. todo::

	Doc: explain what to check in the work file

3. Check that the transfer is ongoing
-------------------------------------
   
.. code-block:: text

	$ ps xjf --user $USER
	PPID    PID   PGID    SID TTY       TPGID STAT   UID   TIME COMMAND
	     1 359567 359297 280600 pts/0    359581 S     5018   0:00 /bin/bash /data/home/globc/moine/CMIP6/ToolBox_cmip6/Remonte_Hendrix/get_files_hendrix ~linea/
	359567 359572 359297 280600 pts/0    359581 S     5018   0:00  \_ /usr/bin/ftp hendrix.meteo.fr

The suprocess ``get_files_hendrix`` called by ``remonte_hendrix`` is running, itself starting the ``ftp hendrix.meteo.fr`` protocol.

User can check that requested data are arriving in the target (output) directory:

.. code-block:: shell-session

	$ cd /data/scratch/globc/$USER/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2
	$ ls
	ARRIVING  list_subdirs.tmp  TMP_WORK
	ls ARRIVING/
	sos_Omon_CNRM-CM6-1_ssp585_r1i1p1f2_gn_201501-201512.nc  tas_Amon_CNRM-CM6-1_ssp585_r1i1p1f2_gr_201501-201512.nc

the 2 expected files are being dowloaded and hosted temporarilly in the ``ARRIVING`` directory.

4. Check that transfer is completed
-----------------------------------
   
If no more processes are running, re-launch the same command. What we want this turn is only update the list of local files.

.. tip::

	You don't need to update the remote list of files since the wish-list remains unchanged. 

.. code-block:: shell-session

    $ cd $HOME/CMIP6/ToolBox_cmip6/Remonte_Hendrix
	$ ./remonte_hendrix -s CNRM-CM6-1_ssp585_r1i1p1f2 -g CMIP6/ScenarioMIP -a linea -o /data/scratch/globc/$USER/demo/CMIP6/ScenarioMIP -l aurelien
	>>> DBG >>> CNRM-CM6-1
	>>> DBG >>>  ssp585
	-----------------------------------------------------------------------------------------------------------------------------------------------
	Ready to get data from Hendrix : ~linea/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/iox/output
	And to copy them at Cerfacs    : /data/scratch/globc/moine/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/ARRIVING
	 
	Log directory is  here    : /data/scratch/globc/moine/workdir/remonte_hendrix/log/CNRM-CM6-1_ssp585_r1i1p1f2
	Working directory is here : /data/scratch/globc/moine/workdir/remonte_hendrix/work/CNRM-CM6-1_ssp585_r1i1p1f2
	 
	Search for pattern : 
	Only get files matching var_table provided in : /data/home/globc/moine/Remonte_Hendrix/input/aurelien_list.txt
	But ignores        : 
	Command applied on list_cerfacs  : 
	Postprocessing applied  : 
	-----------------------------------------------------------------------------------------------------------------------------------------------
	 
	>>> DBG >>> interactive mode
	1. OK to go on with that ? (y/n)
	y
	 
	2. Do you want to restore local (cerfacs) not-netcdf files ? (y/n)  -  WARNING: THIS IS A LONG PROCESS !
	n
	3. Do you want to refresh local (cerfacs) list of files ? (y/n)
	y
	4. Do you want to refresh remote (hendrix) list of files ? (y/n)
	n
	5. Do you want to get the size of the remote (hendrix) files ? (y/n) -  WARNING: THIS IS A LONG PROCESS !
	n
	6. Do you want to start to get the complement now ? (y/n)
	n
	7. Do you want to remove excedentary local (cerfacs) files now ? (y/n)
	n
	/data/scratch/globc/moine/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/TMP_WORK
	-------------------------------------------------------------------------------
	anytime : There is 0 not-netcdf files to restore at cerfacs.
	anytime : There is 0 additionnal files to get from hendrix (above included if you aswered yes to question 2).
	anytime : There is 0 files to remove from cerfacs that are no longer on hendrix. 
	-------------------------------------------------------------------------------
	 
	Status before starting the transfer:
	   - nb_files on hendrix : 2
	   - nb_files at cerfacs : 2
	 
	INFO: PROCESS FINISHED.

Here we see that we have as many files at cerfacs than on hendrix. The wish-list have been correctly downloaded.

On the output directory side, the picture is as follows:

.. code-block:: shell-session

	$ cd /data/scratch/globc/$USER/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2
	$ ls *
	list_subdirs.tmp  sos_Omon_CNRM-CM6-1_ssp585_r1i1p1f2_gn_201501-201512.nc  tas_Amon_CNRM-CM6-1_ssp585_r1i1p1f2_gr_201501-201512.nc

	ARRIVING:

	TMP_WORK:
	sos_Omon_CNRM-CM6-1_ssp585_r1i1p1f2_gn_201501-201512.nc  tas_Amon_CNRM-CM6-1_ssp585_r1i1p1f2_gr_201501-201512.nc

	TO_VALIDATE:
	corrupted  detect_corrupted_files.sh

	VALIDATED:
	sos_Omon_CNRM-CM6-1_ssp585_r1i1p1f2_gn_201501-201512.nc  tas_Amon_CNRM-CM6-1_ssp585_r1i1p1f2_gr_201501-201512.nc

We see that 2 other folders were created: ``TO_VALIDATE`` and ``VALIDATED``. Once the download is finished in ``ARRIVING`` folder, received data are moved into ``TO_VALIDATE/`` directory, and then controlled (corrupted file detection). If correct, they are moved into ``VALIDATED/`` and symbolic links are created at the current floor.

.. important::

	if one or several netCDF file had been detected as corrupted (empty, not correctly closed, uncomplete), they would have been automatically isolated into ``TO_VALIDATE/corrupted/`` and automatically downloaded at the next try

Once download finished, a ``.DONE`` empty flag file is created in the log/ directory:

.. code-block:: shell-session

	$ cd /data/scratch/globc/$USER/workdir/remonte_hendrix/log/CNRM-CM6-1_ssp585_r1i1p1f2 
	$ ls -1
	remonte_hendrix_CNRM-CM6-1_ssp585_r1i1p1f2_anytime_aurelien.DONE
	remonte_hendrix_CNRM-CM6-1_ssp585_r1i1p1f2_anytime_aurelien.log


*Now let’s say your first wish list was incomplete and you want now to  also download ``psl_Amon``:*
  
5. Append the previous wish-list and remove the .DONE flag file
---------------------------------------------------------------

.. code-block:: shell-session

    $ cd $HOME/CMIP6/ToolBox_cmip6/Remonte_Hendrix
	$ echo psl_Amon > input/aurelien_list.txt
	$ /data/scratch/globc/$USER/workdir/remonte_hendrix/log/CNRM-CM6-1_ssp585_r1i1p1f2
	$ rm remonte_hendrix_CNRM-CM6-1_ssp585_r1i1p1f2_anytime_aurelien.DONE

6. Launch remonte_hendrix again
-------------------------------
   
.. code-block:: shell-session
   
	$ ./remonte_hendrix -s CNRM-CM6-1_ssp585_r1i1p1f2 -g CMIP6/ScenarioMIP -a linea -o /data/scratch/globc/$USER/demo/CMIP6/ScenarioMIP -l aurelien
	>>> DBG >>> CNRM-CM6-1
	>>> DBG >>>  ssp585
	-----------------------------------------------------------------------------------------------------------------------------------------------
	Ready to get data from Hendrix : ~linea/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/iox/output
	And to copy them at Cerfacs    : /data/scratch/globc/moine/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/ARRIVING
	 
	Log directory is  here    : /data/scratch/globc/moine/workdir/remonte_hendrix/log/CNRM-CM6-1_ssp585_r1i1p1f2
	Working directory is here : /data/scratch/globc/moine/workdir/remonte_hendrix/work/CNRM-CM6-1_ssp585_r1i1p1f2
	 
	Search for pattern : 
	Only get files matching var_table provided in : /data/home/globc/moine/Remonte_Hendrix/input/aurelien_list.txt
	But ignores        : 
	Command applied on list_cerfacs  : 
	Postprocessing applied  : 
	-----------------------------------------------------------------------------------------------------------------------------------------------
	 
	>>> DBG >>> interactive mode
	1. OK to go on with that ? (y/n)
	y
	 
	2. Do you want to restore local (cerfacs) not-netcdf files ? (y/n)  -  WARNING: THIS IS A LONG PROCESS !
	n
	3. Do you want to refresh local (cerfacs) list of files ? (y/n)
	y
	4. Do you want to refresh remote (hendrix) list of files ? (y/n)
	y
	5. Do you want to get the size of the remote (hendrix) files ? (y/n) -  WARNING: THIS IS A LONG PROCESS !
	n
	6. Do you want to start to get the complement now ? (y/n)
	y
	7. Do you want to remove excedentary local (cerfacs) files now ? (y/n)
	n
	ls: cannot access ./ARRIVING/*.nc: No such file or directory
	ls: cannot access ./TO_VALIDATE/*.nc: No such file or directory
	/data/scratch/globc/moine/demo/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/TMP_WORK
	+ HOST=hendrix.meteo.fr
	+ PATH='~linea/CMIP6/ScenarioMIP/CNRM-CM6-1_ssp585_r1i1p1f2/iox/output'
	+ filter='*_*.nc'
	+ OUTLIST=/data/scratch/globc/moine/workdir/remonte_hendrix/work/CNRM-CM6-1_ssp585_r1i1p1f2/list_hendrix_CNRM-CM6-1_ssp585_r1i1p1f2_anytime_FULL.out
	+ /usr/bin/ftp hendrix.meteo.fr
	Trying 137.129.242.2...
	Interactive mode off.
	-------------------------------------------------------------------------------
	anytime : There is 0 not-netcdf files to restore at cerfacs.
	anytime : There is 1 additionnal files to get from hendrix (above included if you aswered yes to question 2).
	Start the transfer for anytime ... 
	anytime : There is 0 files to remove from cerfacs that are no longer on hendrix. 
	-------------------------------------------------------------------------------
	 
	Status before starting the transfer:
	   - nb_files on hendrix : 3
	   - nb_files at cerfacs : 2

.. tip::

	This time, do not forget to ask for updating the list of files both at cerfacs and on hendrix because your wish-list changed! 

There is one additional file on hendrix to download, corresponding to ``psl_Amon``

.. note::

	In this simple example there was only 1 netCDF file per data set (tas_Amon, tos_Omon, psl_Amon) but you may have several (long time period simulated of high frequency fields splittend into several files)