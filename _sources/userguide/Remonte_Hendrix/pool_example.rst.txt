remonte_hendrix  tutorial-2 : using pool mode
=============================================

*Now let's say you want to get data in serie from 9 over members (r[2-10])*

1. Create the pool
------------------
   
Adapt the ``create_pool_toremh.sh`` header:

.. code-block:: shell-session

	$ cd $HOME/CMIP6/ToolBox_cmip6/Remonte_Hendrix
	$ vi create_pool_toremh.sh

.. code-block:: vim

	#!/bin/bash
	# MP. Moine - Janvier 2020

	here=$(cd $(dirname $0); pwd)
	SRCDIR=${here}
	CMDIR_ROOT="/data/scratch/globc/"${USER}"/workdir/remonte_hendrix/cmd_pool"

	POOL="pool_toremh.in"
	rm -f ${POOL}

	########## USER SECTION #########
	MODEL="CNRM-CM6-1"
	EXPE_FAMILY="ScenarioMIP"
	EXPE="ssp585"
	ACCOUNT="linea"

	FIRST_MEMB=2
	#LAST_MEMB=30
	LAST_MEMB=10

	GROUP="CMIP6/"${EXPE_FAMILY}
	OUTDIR="/data/scratch/globc/$USER/demo/${GROUP}"
	MEMBERS=`seq ${FIRST_MEMB} ${LAST_MEMB}`

	for LIST_OF_VARS in aurelien
	do
	#################################
	for M in ${MEMBERS}
  	do
  	[...]

.. tip::

	“append in the pool”: Comment the ``rm -f ${POOL}`` line if you want to append tasks to a pre existing pool. If you want to create a new pool from scratch, then uncomment.


Now generates the pool file per se:
   
.. code-block:: shell-session
	
	$ ./create_pool_toremh.sh
   
``pool_torem.in`` file has been created in the Remonte_Hendrix source directory where you are. It contains a list of elementary commands (cmd_pool). 

several commands files are created under ``/data/scratch/globc/$USER/workdir/remonte_hendrix/cmd_pool/CNRM-CM6-1_ssp585_r[2-10]i1p1f2`` 

for each of the 9 simulation members listed in ``pool_torem.in``. Each ``cmd_pool`` command file  contains a single ``remonte_hendrix`` command, ready to download the current member.

2. Activate the pool consumer
-----------------------------

The automate that will consume the pool and drive the download processes is ``pool_remonte_hendrix``. To start it simply type:
   
.. code-block:: shell-session

	$ nohup ./pool_remonte_hendrix >/dev/null 2>&1 &
   
Up to 6 transfers (pool tasks) can run in parallel. You can change this default threshold buy changing ``nb_runs_max=6`` in the script ``pool_remonte_hendrix``.


3. Have a look to the log, status and work files
------------------------------------------------

A ``pool_remonte_hendrix.log`` file is generated in the source directory. It is the log file of the pool consumer.

Under:

.. code-block:: text

	/data/scratch/globc/$USER/workdir/remonte_hendrix/log/CNRM-CM6-1_ssp585_r[2-10]i1p1f2

you can find, depending on the time you look at, one of the 3 following status files:

	-  ``.RUN`` indicates that download process is ongoing
	- ``.CORR`` indicates that corrupted files were detected 
	- ``.DONE`` indicates that download process is finished 

And under:

.. code-block:: text

	/data/scratch/globc/$USER/workdir/remonte_hendrix/work/CNRM-CM6-1_ssp585_r[2-10]i1p1f2

there are the work files listing the files matching the request (wish-list) present on hendrix, at cerfacs and the ones to be downloaded, by difference.

.. caution::

	This log status may be a false information. If you detect that the associated remonte_hendrix process is no longer running, then just destroy this ``.RUN`` status file. The pool automate will restart it automatically.

.. todo::

	Code: find a solution for this .RUN problem



   