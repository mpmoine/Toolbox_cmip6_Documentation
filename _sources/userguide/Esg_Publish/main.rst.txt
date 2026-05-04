.. _ref_chapter_esgf_publish:

How to Publish on ESGF?
=======================


Principle
---------

``Esg_publish`` is a set of shell scripts used at Cerfacs to publish CMIP6 data on ESGF network. 

.. note::

	Publication is a push-forward action. To turn back its required to use post Errata on the the ES-DOC Errata Service and to unpublish, possibly republish (cf. :ref:`ref_chapter_esgf_unpublish`)

Prerequisits
------------

Publishing on ESGF supposes you have sucessfully prepared the data and generated the mapfiles (cf. :ref:`ref_chapter_build_mapfiles`):

	- data are stored in the DRS tree structure on ``scylla`` under ``/data/ESGF-CMIP6/data`` disk space
	- mapfiles are stored on ``scylla`` under ``/data/ESGF-CMIP6/mapfile`` disk space

.. caution::

	Be careful that the mapfiles were well generated and that the dataset is complete (all the netCDF files are in the DRS and uncorrupted) before starting the publication.

.. note::

	A dataset is the ensemble of netCDF files composing a variable (e.g. ``tas``) in a given table (e.g. ``Amon``)


Once this epiode over, you are ready to start the ESGF publication per se. 

Connect on the ESGF-CNRM datanode
---------------------------------

The publication process takes place on the Meteo-France/CNRM-ESGF production node (esg1) using a shared login (esgpub). Access restricted to Eric Gerbier, Laurent Franchistéguy and Marie-Pierre Moine.

Connect to ``esg1`` node:

.. code-block:: shell-session

	$ ssh dogon
	$ ssh esgpub@esg1.umr-cnrm.fr

And switch the the publication source directory:

.. code-block:: shell-session

	$ cd /home/esgpub/cerfacs_mpm/sources/Esg_Publish

``Esg_Publish`` is the sources directory from ToolBox_cmip6 that have been copied on esg1.

A NFS disk mount enable the scylla disk space to be visible from esg1 as ``/data/cerfacs`` and ``/mapfile/cerfacs``

Publish using the automatic/pooling method
------------------------------------------

First you have to generate a pool of publication jobs using the ``create_pool_topub.sh`` script

Edit the header section to specify with experiment/members to be published):

.. code-block:: text

	#!/bin/bash
	# MP. Moine - Juillet 2019

	MAP_ROOT='/mapfile/cerfacs/CMIP6'

	MIP="DCPP"
	INSTITUTE="CNRM-CERFACS"
	MODEL="CNRM-CM6-1"
	EXPE="dcppC-amv-pos"
	FIRST_MEMB=1
	LAST_MEMB=25
	MEMBERS=`seq ${FIRST_MEMB} ${LAST_MEMB}`
	TABLES=`cat ./liste_tables_${MIP}.txt`
	POOL="pool_topub.in"

	rm -f ${POOL}
	[...]

.. important::

	The ``liste_tables_${MIP}.txt`` file list the CMIP6 Tables to be published. Change its content if you want to publish less or more tables.

Create the pool:

.. code-block:: shell-session

	$ ./create_pool_topub.sh

A list of mapfile input directories is created: ``pool_topub.in``

The input directory granularity digs down to the Table level, e.g. of pool.in content:

.. code-block:: text

	/mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-amv-pos/r1i1p1f2/Amon
	/mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-amv-pos/r2i1p1f2/Lmon
	/mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-amv-pos/r3i1p1f2/day
 
All subdirectories will be considered, i.e. each data set in each Table will be published. Task parallelism is exploited, launching one job per dataset (i.e. variable in the Table), up to ``nb_runs_max=5`` jobs simultaneousely (including jobs run by CNRM). The list is automatically consumed until depletion.

Now you are ready to launch the publication automaton:

.. code-block:: shell-session

	$ nohup ./pool_publication >/dev/null 2>&1 &


Publish using the manual method
-------------------------------

Alternatively you can drive manually the publication process. To do so, forget about pool stuff and launch direclty the ``job_publication.sh`` script. For e.g.:

.. code-block:: shell-session
	
	$ ./job_publication -i /mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-amv-pos/r1i1p1f2/Amon -m on -d off 

``-m`` option means that a publication process will be launch for each variable of the Amon Table, in the above example:

.. code-block:: vim

	/mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-amv-pos/r1i1p1f2/Amon:
	clivi  clwvi    hfls  hur   hus   pr   prsn  ps   rlds    rlus  rlutcs  rsdscs  rsus    rsut    sbl      ta   tasmax  tauu  ts  uas  vas  zg
	clt    evspsbl  hfss  hurs  huss  prc  prw   psl  rldscs  rlut  rsds    rsdt    rsuscs  rsutcs  sfcWind  tas  tasmin  tauv  ua  va   wap


Allowed command line options are described when invoking the help:

.. code-block:: shell-session

	$ ./job_publication -h
	---------------------------------------------------------------------------------------------------------------------------------------------
	usage ./job_publication  -i [INPUT_DIR] -m [MULTIPLE_JOBS] -d [DRY_RUN] -t [TEST_MODE]
	---------------------------------------------------------------------------------------------------------------------------------------------
	* -i [INPUT_DIR]         : Input directory containing the mapfiles, e.g. /data/ESGF-CMIP6/mapfile/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-amv-pos/r1i1p1f2/Amon
	* -m [MULTIPLE_JOBS]     : Run a separate publication job for each directory bellow INPUT_DIR fold (on/off)
	                         : In the above example, a separate job for each variable in table Amon.
	                         : Otherwise all a single publication job will handle all of the sub-directories sequencially
	* -d [DRY_RUN]           : Do not perform any publication, only dry-run (on/off)
	* -t [TEST_MODE]         : Publication test mode (on/off)
	---------------------------------------------------------------------------------------------------------------------------------------------


How it works backstage
----------------------

What the publication automaton do?
++++++++++++++++++++++++++++++++++

``pool_publication`` is the automaton that consumes the input list of mapfiles and launches the publication process:

	- it checks the number of publication processes already in progress on ``esg1`` (including the ones run by CNRM)
	- if there are less than the maximum number of processes allowed (``nb_runs_max=5``), it will consume the mapfiles from the pool of up to ``nb_runs_max`` jobs simultaneously. As soon as there are nb_runs_max jobs in the pipe it stops the exploration of the pool
	- it launches the publication script ``job_publication.sh`` for the current Table
	- ``job_publication.sh`` launches in its turn the publication for each sub directory of this Table (i.e. each variable). Again, up to nb_runs_max simultaneous publication processes (actually with a 5 seconds delay to avoid simultaneous authentification requests to the IPSL IndexNode). This means that a table is rarely published in full at the first passage
	- for each dataset, ``job_publication.sh`` checks its publication status:
		- if already done (presence of a ``log.DONE`` flag file), do not try to do it again
		- if in progress (presence of a ``log.ONGOING`` flag file), let it continue, without restarting it
		- if never done, start it
	- once nb_runs_max processes are running, ``pool_publication`` waits 5 min  then restarts its  attempt of pool consumption
	- when a table is fully published (i.e. all its datasets are published), ``job_publication.sh`` eliminates it from the ``pool_topub.in`` list
	- in order not to distort the current pool, the deletion is done on a temporary file ``pool_topub.next`` that will be taken as ``pool_topub.in`` at the next reboot of ``pool_publication``

``pool_publication`` runs in background as a permanent task (infinite while).


What is actually done when publishing?
++++++++++++++++++++++++++++++++++++++

For each dataset submitted, the publication proceed in 3 steps:

	1. Publish to the **local Postgres database**
	2. Publish to the **local Thredds server**
	3. Publish to the **Solr index node** (credential required)

.. todo::
	Doc: give more details on publication steps

The core publication script is ``./bin/publication.sh`` *(written by E. Gerbier - CNRM, slightly adapted)*. 

It calls the `esgpublish`` python tool were installed on CNRM datanode by E. Gerbier. Sources and documentation is available at https://github.com/ESGF/esg-publisher.


log, status and job files
+++++++++++++++++++++++++

When running in pool mode, the following log files are generated:

.. code-block:: text

	/home/esgpub/cerfacs_mpm/sources/Esg_Publish:
	-rw-rw-r--. 1 esgpub esgpub   42354 19 nov.  11:12 pool_topub.prev
	-rw-rw-r--. 1 esgpub esgpub   20007 20 nov.  07:07 pool_topub.in
	-rw-rw-r--. 1 esgpub esgpub   16170 20 nov.  14:37 pool_topub.next.bak
	-rw-rw-r--. 1 esgpub esgpub   16081 20 nov.  14:45 pool_topub.next
	-rw-rw-r--. 1 esgpub esgpub 2105165 20 nov.  14:46 pool_publication.log

``pool_topub.*`` are files for pool handling. 

``pool_publication.log`` is the log file of the ``pool_publication`` script. It enables to follow the overall publication progress.

Whatever the running mode you chose, log and status files are created in a ```workdir```:

.. code-block:: text

	/home/esgpub/cerfacs_mpm/workdir/esg_publish/log/CMIP6/DCPP/CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2:
	-rw-rw-r--. 1 esgpub esgpub  792 20 nov.  07:35 esgpublish_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_Amon_tas.log.1
	-rw-rw-r--. 1 esgpub esgpub 2869 20 nov.  07:36 esgpublish_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_Amon_tas.log.2
	-rw-rw-r--. 1 esgpub esgpub  181 20 nov.  07:36 esgpublish_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_Amon_tas.log.3
	-rw-rw-r--. 1 esgpub esgpub 2425 20 nov.  07:36 job_publication_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_Amon_tas.out
	-rw-rw-r--. 1 esgpub esgpub    0 20 nov.  07:36 esgpublish_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_Amon_tas.log.DONE
	-rw-rw-r--. 1 esgpub esgpub 2160 20 nov.  07:36 job_publication_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_Amon_tas.err


``esgpublish_*.log.<1-3>`` are the logs corresponding to the 3 esgpublish steps listed above. 

``esgpublish_*.log.DONE`` is an empty status files indicating that the publication of the current dataset is finished. When ongoing, the status file is ``esgpublish_*.log.ONGOING``

.. caution::

	``esgpublish_*.log.DONE`` does not guarantee that the publication is successful but only that the 3 steps were run

.. todo::

	Code: improve this by checking the ``SUCCESSFUL`` keyword in log.3

Directive files containing the publication job are created for each dataset bieng published on ``/home/esgpub/cerfacs_mpm/workdir/esg_publish/job``


FAQs
----

How to control what is running?
+++++++++++++++++++++++++++++++

.. code-block:: shell-session

	$ ps -edf |grep publication
	esgpub    2096   930  0 08:55 pts/1    00:00:00 sh publication.sh /mapfile/cnrm/CMIP6/ScenarioMIP/CNRM-CERFACS/CNRM-ESM2-1/ssp245/r8i1p1f2/Amon
	esgpub    3636  3180  0 08:57 pts/3    00:00:00 sh publication.sh /mapfile/cnrm/CMIP6/ScenarioMIP/CNRM-CERFACS/CNRM-ESM2-1/ssp245/r8i1p1f2/AERmon
	esgpub   41088     1  0 nov.19 ?       00:00:00 /bin/bash ./pool_publication
	esgpub   61990 41088  0 13:10 ?        00:00:00 /bin/bash ./job_publication -i /mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-ipv-NexTrop-pos/r6i1p1f2/LImon -m on
	esgpub   62986 61990  0 13:11 ?        00:00:00 sh /home/esgpub/cerfacs_mpm/workdir/esg_publish/job/job_publication_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_LImon_snc
	esgpub   62988 62986  0 13:11 ?        00:00:00 /bin/bash /home/esgpub/cerfacs_mpm/sources/Esg_Publish/bin/publication.sh -m CMIP6 -i /mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-ipv-NexTrop-pos/r6i1p1f2/LImon/snc -l /home/esgpub/cerfacs_mpm/workdir/esg_publish/log/CMIP6/DCPP/CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2/esgpublish_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_LImon_snc.log -t off -d off
	esgpub   63161 61990  0 13:11 ?        00:00:00 sh /home/esgpub/cerfacs_mpm/workdir/esg_publish/job/job_publication_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_LImon_snd
	esgpub   63168 63161  0 13:11 ?        00:00:00 /bin/bash /home/esgpub/cerfacs_mpm/sources/Esg_Publish/bin/publication.sh -m CMIP6 -i /mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-ipv-NexTrop-pos/r6i1p1f2/LImon/snd -l /home/esgpub/cerfacs_mpm/workdir/esg_publish/log/CMIP6/DCPP/CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2/esgpublish_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_LImon_snd.log -t off -d off
	esgpub   63351 61990  0 13:12 ?        00:00:00 sh /home/esgpub/cerfacs_mpm/workdir/esg_publish/job/job_publication_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_LImon_snw
	esgpub   63353 63351  0 13:12 ?        00:00:00 /bin/bash /home/esgpub/cerfacs_mpm/sources/Esg_Publish/bin/publication.sh -m CMIP6 -i /mapfile/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-ipv-NexTrop-pos/r6i1p1f2/LImon/snw -l /home/esgpub/cerfacs_mpm/workdir/esg_publish/log/CMIP6/DCPP/CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2/esgpublish_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_LImon_snw.log -t off -d off

In this example, we see that there is 2 publication jobs run by the CNRM and 3 jobs run by CERFACS. We are on November 20th and the pool runs since yesterday. If you want to suspend the publication in pool mode, just kill the ``pool_publication`` process.

.. caution::

	It is highly recommended not to interrupt the elementary publication processes. Leave them roll to the end.


How to know if publication succeded?
++++++++++++++++++++++++++++++++++++

Publication is sucessfull when : 

* ``log.1`` contains the following lines:

.. code-block:: text

	INFO       2020-11-20 07:35:14,870 Created PID connector.
	INFO       2020-11-20 07:35:15,300 Creating dataset: CMIP6.DCPP.CNRM-CERFACS.CNRM-CM6-1.dcppC-ipv-NexTrop-pos.r6i1p1f2.Amon.tas.gr
	INFO       2020-11-20 07:35:15,301 Scanning /data/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-ipv-NexTrop-pos/r6i1p1f2/Amon/tas/gr/v20201118/tas_Amon_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_gr_185001-185912.nc
	INFO       2020-11-20 07:35:15,705 Assigned PID to dataset CMIP6.DCPP.CNRM-CERFACS.CNRM-CM6-1.dcppC-ipv-NexTrop-pos.r6i1p1f2.Amon.tas.gr.v20201118: hdl:21.14100/be6dcd80-a95e-3121-af84-16656ad38fb3
	INFO       2020-11-20 07:35:15,706 New dataset version = 20201118
	INFO       2020-11-20 07:35:15,706 Adding file info to database
	INFO       2020-11-20 07:35:15,780 Aggregating variables
      
* ``log.2`` file contains:

.. code-block:: text

	INFO       2020-11-20 07:35:17,404 Created PID connector.
	INFO       2020-11-20 07:35:17,405 Opening connection to RabbitMQ...
	INFO       2020-11-20 07:35:17,415 Connecting to 136.172.11.46:5671 with SSL
	INFO       2020-11-20 07:35:17,560 Writing THREDDS catalog /esg/content/thredds/esgcet/359/CMIP6.DCPP.CNRM-CERFACS.CNRM-CM6-1.dcppC-ipv-NexTrop-pos.r6i1p1f2.Amon.tas.gr.v20201118.xml
	INFO       2020-11-20 07:35:17,723 Connection to RabbitMQ at handle-esgf-trusted.dkrz.de opened... (2020-11-20T07:35:17.723763+00:00)
	INFO       2020-11-20 07:35:17,770 Ready to publish messages to RabbitMQ.
	INFO       2020-11-20 07:35:17,983 Requesting to publish PID for dataset "CMIP6.DCPP.CNRM-CERFACS.CNRM-CM6-1.dcppC-ipv-NexTrop-pos.r6i1p1f2.Amon.tas.gr" (version 20201118) and its files at "esg1.umr-cnrm.fr" (handle hdl:21.14100/be6dcd80-a95e-3121-af84-16656ad38fb3).
	INFO       2020-11-20 07:35:17,994 Writing THREDDS ESG master catalog /esg/content/thredds/esgcet/catalog.xml
	INFO       2020-11-20 07:35:22,821 First message published to RabbitMQ.
	INFO       2020-11-20 07:35:22,870 Received first message confirmation from RabbitMQ.
	INFO       2020-11-20 07:35:35,217 Reinitializing THREDDS server
	INFO       2020-11-20 07:36:37,740 Closing PID module. No pending messages. (2020-11-20T07:36:37.740330+00:00)
	INFO       2020-11-20 07:36:37,741 All messages sent and confirmed. Closing.
	INFO       2020-11-20 07:36:37,741 Closing channel (999): 'Normal finish. (not reopen)' on <Channel number=1 OPEN conn=<SelectConnection OPEN socket=('172.31.13.115', 41866)->('136.172.11.46', 5671) params=<ConnectionParameters host=handle-esgf-trusted.dkrz.de port=5671 virtual_host=esgf-pid ssl=True>>>
	INFO       2020-11-20 07:36:37,742 Closing connection (999): Normal finish. (not reopen)
	INFO       2020-11-20 07:36:37,742 Connection.close is waiting for 1 channels to close: <SelectConnection CLOSING socket=('172.31.13.115', 41866)->('136.172.11.46', 5671) params=<ConnectionParameters host=handle-esgf-trusted.dkrz.de port=5671 virtual_host=esgf-pid ssl=True>>
	INFO       2020-11-20 07:36:37,742 After close down: All messages were published and confirmed.
	INFO       2020-11-20 07:36:37,788 Received <Channel.CloseOk> on <Channel number=1 CLOSING conn=<SelectConnection CLOSING socket=('172.31.13.115', 41866)->('136.172.11.46', 5671) params=<ConnectionParameters host=handle-esgf-trusted.dkrz.de port=5671 virtual_host=esgf-pid ssl=True>>>
	INFO       2020-11-20 07:36:37,834 Disconnected from RabbitMQ at handle-esgf-trusted.dkrz.de:5671 (999): Normal finish. (not reopen)
	INFO       2020-11-20 07:36:37,835 Connection to RabbitMQ was closed. Reason: Normal finish. (not reopen).
	INFO       2020-11-20 07:36:37,835 Connection to handle-esgf-trusted.dkrz.de closed.
	INFO       2020-11-20 07:36:37,835 Stopped listening for RabbitMQ events (2020-11-20T07:36:37.835794+00:00).                                             

* And ``log.3`` ends with the ``SUCCESSFUL`` keyword:

.. code-block:: text

	INFO       2020-11-20 07:36:39,476 Publishing: CMIP6.DCPP.CNRM-CERFACS.CNRM-CM6-1.dcppC-ipv-NexTrop-pos.r6i1p1f2.Amon.tas.gr
	INFO       2020-11-20 07:36:39,904   Result: SUCCESSFUL


* If evreything went well, the ``.out`` file has ``code retour 0`` for each step:

.. code-block:: text

	:: CV SUCCESS :: /data/cerfacs/CMIP6/DCPP/CNRM-CERFACS/CNRM-CM6-1/dcppC-ipv-NexTrop-pos/r6i1p1f2/Amon/tas/gr/v20201118/tas_Amon_CNRM-CM6-1_dcppC-ipv-NexTrop-pos_r6i1p1f2_gr_185001-185912.nc
	step 1 code retour 0
	>>>
	>>> Step 2. Publish to local Thredds server
	step 2 code retour 0
	>>>
	>>> Step 3. Publish to index node
	step 3 code retour 0
	>>> Finished on :  date


* You may see some warnings or errors in ``.out`` that are not critical and you can ignore them:

.. code-block:: text

	>>> Step 1. Publish to local postgres database
	WARNING: --create-cim failed:

	     Traceback (most recent call last):
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/esgcet/publish/cim.py", line 38, in create_cim_from_dmap
	          self._create_cim_from_dmap(dmap)
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/esgcet/publish/cim.py", line 55, in _create_cim_from_dmap
	          self._do_import()
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/esgcet/publish/cim.py", line 22, in _do_import
	          self.cdf2cim = __import__("cdf2cim")
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/cdf2cim/__init__.py", line 35, in <module>
	          from cdf2cim.io_manager import dump as _dump
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/cdf2cim/io_manager.py", line 20, in <module>
	          import cf
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/cf/__init__.py", line 101, in <module>
	          from .variable             import Variable
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/cf/variable.py", line 19, in <module>
	          from .cfdatetime   import dt
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/cf/cfdatetime.py", line 28, in <module>
	          from .units     import Units
	        File "/usr/local/conda/envs/esgf-pub/lib/python2.7/site-packages/cf/units.py", line 218, in <module>
	          assert(0 == _ut_unmap_symbol_to_unit(_ut_system, _c_char_p('Sv'), _UT_ASCII))
	      AssertionError  

	Continuing after --create-cim failure:

* You can also ignore metadata errors in the ``.err`` file:

.. code-block:: text

	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error reading units system
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: creating dimlessnew base unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error mapping dimless 'eq' unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: creating dimless unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error mapping dimless unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error creating percent unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error mapping percent unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: creating psuunit unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error mapping psu unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: creating dimless unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error mapping PSS-78 unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: creating Practical Salinty Scale 78 unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	C Traceback:
	! In function: 

	!!!!!!!!!!!!!!!!!!!!!!!!!
	!
	! Error: Udunits: Error mapping Practical Salinity Scale 78 unit
	!
	!!!!!!!!!!!!!!!!!!!!!!!!!


	real	1m27.360s
	user	0m16.068s
	sys	0m8.478s


How to verify that data are visible on ESGF?
++++++++++++++++++++++++++++++++++++++++++++


.. todo::

	Doc: insert ESGF Search Interface snapshot + CMIP6 data holding


How to cure failed publications?
++++++++++++++++++++++++++++++++


Sometimes, publication of datasets failed whereas it shoud not (no metadata error), due to THREDDS catalog failure, TOMCAT server bad response, concurent access to Solr Index, etc. When publication have been performed with publication scripts prior to 4 August 2021, they were erroneousely considered as done (``.DONE`` log file created). To resubmit to publication failed datasets, the script ``search_failed_pub.sh`` was developped. After 4 August 2021, a success test have been added to the publication workflow and this curation should no longer be necessary (to check):

.. code-block:: text

	commit 9a1894422bd3a57effefaeb5a6292dd19b2e9486 (HEAD -> master, origin/master, origin/HEAD)
	Author: Marie-Pierre Moine <moine@cerfacs.fr>
	Date:   Wed Aug 4 11:38:08 2021 +0200

    add a SUCCESSFUL test in publication.sh

What this script does is, for a given CMIP6 experiment (all members), look for datasets whose publication failed, delete the associated ``.DONE`` log files and build the list of the corresponding mapfiles. The experiment whose publication is to restore is defined in a configuration file, for instance ``config_PAMIP_pdSST-pdSIC.txt`` :


.. code-block:: text

	#!/bin/bash
	# MP. Moine - Juillet 2021
	# 

	#--- 1. CONFIGURATION

	dry_run="false"
	MIP_ERA=CMIP6
	MIP=PAMIP
	MODEL=CNRM-CM6-1
	EXPERIMENT=pdSST-pdSIC
	FIRST_MEMBER=1
	LAST_MEMBER=300
	VARIANT=i1p1f2

To look for the failed datasets for the given experiment (all members), simply run the ``search_failed_pub.sh`` script:

.. code-block:: shell-session

	$ cd /home/esgpub/cerfacs_mpm/sources/Esg_Publish/curation
	$ ln -sf config_PAMIP_pdSST-pdSIC.txt config.txt
	$ ./search_failed_pub.sh

The list of mapfiles to resubmit to publication is ``list_FAILED_MAPFILES_UNIQ.txt``, created under: 

.. code-block:: shell-session

	$ cd /home/esgpub/cerfacs_mpm/workdir/esg_publish/curation/CMIP6/PAMIP/CNRM-CM6-1_pdSST-pdSIC_r1-300i1p1f2
	$ cat list_FAILED_MAPFILES_UNIQ.txt
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/6hrPlev/pr
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/6hrPlev/psl
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/6hrPlev/tas
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/6hrPlev/uas
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/6hrPlev/vas
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/6hrPlev/zg1000
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/AERday/zg500
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/CFday/ps
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/day/clt
	/mapfile/cerfacs/CMIP6/PAMIP/CNRM-CERFACS/CNRM-CM6-1/pdSST-pdSIC/r104i1p1f2/day/hfls
	[...]

To resubmit these mapfiles to publication:

.. code-block:: shell-session

	$ cd /home/esgpub/cerfacs_mpm/sources/Esg_Publish
	$ cp /home/esgpub/cerfacs_mpm/workdir/esg_publish/curation/CMIP6/PAMIP/CNRM-CM6-1_pdSST-pdSIC_r1-300i1p1f2/list_FAILED_MAPFILES_UNIQ.txt pool_topub.in
	$ nohup ./pool_publication_ds >/dev/null 2>&1 &

where ``pool_publication_ds`` is for publishing at the dataset level (one dataset by one, and not a the granularity of the table).


.. caution::

	Be careful not to have another classical `per table` publication ``pool_publication`` running before overwitting `pool_topub.in` by `list_FAILED_MAPFILES_UNIQ.txt`.

.. tip::

	You can append on thy fly, while running, the list `pool_topub.in` with mapfiles for another experiment by using `cat >>` instead of `cp`

To verify if the curation process is correctly finished, just run the ``search_failed_pub.sh`` script once again. Repeat the operation the operation `search failed + publish` untill the ``list_FAILED_MAPFILES_UNIQ.txt`` file is empty if using a publication script prior to 4 August 2021.


Special : Publication of CNRM simulations 
-----------------------------------------

.. toctree:: 
	:maxdepth: 1

	Special CNRM publication <special_cnrm_pub.rst>







