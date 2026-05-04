
Spécial Publication de données CNRM
===================================

Engagements
-----------

* a1. Marie-Pierre ne prend pas d'engagement sur la dépublication/republication de simulations CNRM existantes. 

* a2. En cas d'erreur à la publication, Marie-Pierre sollicitera l'IPSL ou Eric si le problème est dû au processus de publication ou le responsable du compte ``mgie002`` si c'est un problème de métadonnée afin qu'il effectue un post-traitement correctif.

Mode opératoire 
---------------

b. mode opératoire publication CORDEX
+++++++++++++++++++++++++++++++++++++

* b1. dépôt des simulations à publier sur serveurs esg-data* sous ``/data/cnrm/depot/CORDEX`` par Florence qui donne ensuite le feu vert de publication à MPM par mail

* b2. calcul des mapfile (par MPM) sur serveur ``esg-data2`` avec compte ``esgpub`` (Marie-Pierre redonne sa clé publique à Eric pour accès à esg-data2) grâce au script ``prep_cordex.sh`` lancé après dépôt fichier ``ok`` habituel (n° de version) : 

.. code-block:: shell-session

	$ sh prep_cordex.sh

b3. publication (par MPM) sur serveur ``esg1`` avec compte ``esgpub`` :


.. code-block:: shell-session

	$ export PROJECT=cordex
	$ sh publication.sh <path_to_mapfile_directory>


c. mode opératoire publication CMIP6
++++++++++++++++++++++++++++++++++++

* c1. transfert des données à publier du compte Hendrix du simulanceur sur le compte Hendrix ``mgie002`` (nécessité d'identifier un collègue GMGEC reprenant la responsabilité du compte mgie002, transfert des données à réaliser avec commande ``smove`` fournie par la DSI et seulement disponible pour ce compte mgie002)

* c2. transfert des données du compte Hendrix ``mgie002`` vers répertoire ``/data/cnrm/depot/CMIP6`` des serveurs ``esg-data*`` (par responsable du compte mgie002 qui donne ensuite le feu vert de publication à MPM par mail)

* c3. calcul des mapfile (par MPM) sur serveur ``esg-data1`` avec compte esgpub grâce au script ``prep_cmip.sh`` lancé après dépôt fichier ``ok`` habituel (n° de version) : 

.. code-block:: shell-session

	$ sh prep_cmip.sh

* c4. publication (par MPM) sur serveur ``esg1`` avec compte ``esgpub`` :

.. code-block:: shell-session
    
    $ export PROJECT=cmip6
	$ sh publication.sh <path_to_mapfile_directory>


Mise en oeuvre : un exemple de publication CORDEX
-------------------------------------------------

.. note::

	L’intégrité des fichiers pour chaque dataset (fichiers non corrompus et jeu complet) est garantie par la personne responsable du dépôt des données dans le répertoire de dépôt ``/data/cnrm/depot/CORDEX``


1. Repérage des données à publier
+++++++++++++++++++++++++++++++++

Identifier les tables sur le dépôt (ici celui de CORDEX) :

.. code-block:: shell-session

	$ ssh esg-data2
	$ cd /data/cnrm/depot/CORDEX
	$ ls -1 *.nc |cut -d"_" -f 8 |sort -u
	1hr
	3hr
	6hr

Vérifier sur ESGF que la simulation déposée, en l'occurrence ``EUR-11_MOHC-HadGEM2-ES_rcp85_r1i1p1_CNRM-ALADIN63_v1`` n’a pas déjà été *partiellement publiée*. Si c’est le cas, repérer le numéro de version et le mettre dans un fichier nommé ``ok`` (fichier qui doit être localisé dans le dépôt). 


Ici on est dans ce cas de publication partielle de cette simulation, et le numéro de version est : ``20191004``

.. code-block:: shell-session

	$ ssh esg-data2
	$ cd /data/cnrm/depot/CORDEX
	$ echo "20191004" > ok

Avant cette publication, il y avait déjà 150 datasets sur l’ESGF pour cette simulation (publiés par Laurent F.)

.. caution::

	La publication que l'on s'aprête à effectuer est donc une *publication complémentaire*. Qui plus est des variables des tables *(1hr, 3hr, 6hr)* ont déjà été publiées, ce qui nous obligera à donner les ordres de publication à la granularité du dataset (et non de la table). 


2. Génération des mapfiles
++++++++++++++++++++++++++

 On est maintenant prêt à générer les mapfiles pour l’ensemble des données du dépôt. 


.. important ::

	La génération des mapfile CORDEX doit être impérativement être faite sur ``esg-data2`` 

Lancement de la génération des mapfiles :

.. code-block:: shell-session

	$ ssh esg-data2
	$ cd /home/esgpub
	$ nohup  ./prep_cordex.sh >/dev/null 2>&1 &

Le script ``prep_cordex.sh`` (situé sur le HOME de esg-data2) va automatiquement *consommer* les données présentes dans le dépôt CORDEX, mettre les données à la DRS dans le répertoire ``data`` :

.. code-block:: text

	/data/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/

et généner les mapfiles dans le répertoire ``mapfiles`` :

.. code-block:: text

	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/


3.Vérification que la génération des mapfiles s'est bien passée
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Une fois les mapfiles générés, il faut vérifier que le répertoire de dépôt est bien vide et, le cas échéant, supprimer le fichier ``ok``

.. code-block:: shell-session

	$ ssh esg-data2
	$ cd /data/cnrm/depot/CORDEX
	$ rm ok

Et également contrôler que le nombre de datasets

.. code-block:: shell-session

	$ ssh esg-data2
	$ cd /data/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1
	$ find */* -maxdepth 0 -type d -ctime -7 |wc -l
	51

Correspond au nombre de mapfiles :

.. code-block:: shell-session

	$ ssh esg-data2
	$ cd /mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1
	$ find . -name "*.map*" -ctime -7 |wc -l
	51

.. note::

 	On effectue ici les contrôles sur les fichiers de mapfiles et répertoires data crées il y a moins de 7 jours, car cette opération intervient plus d'une semaine après la dernière. Ce sera bien sûr à adapter au cas par cas.


4. Publication
++++++++++++++

Pour publier l'ensemble de ces 51 nouveaux datasets, on commence par créer la liste des mapfiles à publier (là encore la règle *moins de 7 jours* à adapter), ``listof_mapfiles.TOPUB`` puis, on va boucler sur cette liste, en extrayant automatiquement le ``<path_to_mapfiles>``, à la granularité du dataset. 


.. code-block:: shell-session

	$ ssh esg1
	$ cd /home/esgpub
	$ find /mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1  -name "*.map*" -ctime -7 > listof_mapfiles.TOPUB
	$ while read map ; do path2map=${map%%/v20191004*} ; echo $path2map ; done < listof_mapfiles.TOPUB
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/hus200
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/hus500
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/hus700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/hus850
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/hus925
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ta200
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ta500
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ta700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ta850
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ta925
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ua200
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ua500
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ua700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ua850
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/ua925
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/va200
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/va500
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/va700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/va850
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/va925
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/zg200
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/zg500
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/zg700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/zg850
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/6hr/zg925
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/1hr/ua100m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/1hr/va100m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/hus50m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/ta50m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/ua100m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/ua150m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/ua200m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/ua250m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/ua50m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/ua700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/va100m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/va150m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/va200m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/va250m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/va50m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/va700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg100m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg150m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg200m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg200
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg250m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg500
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg50m
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg700
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg850
	/mapfile/cnrm/CORDEX/output/EUR-11/CNRM/MOHC-HadGEM2-ES/rcp85/r1i1p1/CNRM-ALADIN63/v1/3hr/zg925


.. important::

	La publication se passe obligatoirement sur ``esg1``


.. code-block:: shell-session

	$ ssh esg1
	$ export PROJECT=cordex ; while read map ; do path2map=${map%%/v20191004*} ; echo $path2map ; publication.sh $path2map ; [ $? -eq 0 ] && echo $map >> listof_mapfiles.PUB ; done < listof_mapfiles.TOPUB


5. Vérifier que la publication s’est bien passée
++++++++++++++++++++++++++++++++++++++++++++++++

On inspecte les derniers log files en date (pas facile car dans le répertoire ``logs/`` contient les logs à plat de toutes les publications effectuées à ce jour)

.. code-block:: shell-session

	$ ssh esg1
	$ cd /home/esgpub/logs
	$ for f in `find . -maxdepth 1 -name "log.*.3" -ctime -1` ; do grep "Result: SUCCESSFUL" $f ; done |wc -l
	51

Les 51 datasets sont bien ``SUCCESSFUL``.

Il faut attendre 1h ou 2h avant de les voir apparaître sur le portail ESGF/CORDEX: https://esgf-node.ipsl.upmc.fr/search/cordex-ipsl/. On pourra constater que le nombre de dataset publiés pour cette simulation passe bien de 150 à 201(=150+51).



Mise en oeuvre : un exemple de publication CMIP6
------------------------------------------------

.. note::

	L’intégrité des fichiers pour chaque dataset (fichiers non corrompus et jeu complet) est garantie par la personne responsable du dépôt des données dans le répertoire de dépôt ``/data/cnrm/depot/CMIP6``


1. Repérage des données à publier
+++++++++++++++++++++++++++++++++

Identifier les tables sur le dépôt (ici celui de CMIP6) :

.. code-block:: shell-session

	$ ssh esg-data1
	$ cd /data/cnrm/depot/CMIP6
	$ ls -1 *.nc |cut -d"_" -f 8 |sort -u
	SIday
	SImon

Vérifier sur ESGF que la simulation déposée, en l'occurrence ``CNRM-CM6-1_piControl_r1i1p1f2`` n’a pas déjà été *partiellement publiée*. Si c’est le cas, repérer le numéro de version et le mettre dans un fichier nommé ``ok`` (fichier qui doit être localisé dans le dépôt). 


Ici on est dans ce cas de publication partielle de cette simulation, et le numéro de version est : ``20180814``

.. code-block:: shell-session

	$ ssh esg-data1
	$ cd /data/cnrm/depot/CMIP6
	$ echo "20180814" > ok

Avant cette publication, il y avait déjà 300 datasets sur l’ESGF pour cette simulation (publiés par Laurent F.)

.. caution::

	La publication que l'on s'aprête à effectuer est donc une *publication complémentaire*. Aucune variables des tables *(SImon, SIday)* n'ont été publiées : on pourrait donc donner les ordres de publication à la granularité du table, mais on le fera quand même, par prudence, à la granularité du dataset. 


2. Génération des mapfiles
++++++++++++++++++++++++++

 On est maintenant prêt à générer les mapfiles pour l’ensemble des données du dépôt. 


.. important ::

	La génération des mapfile CMIP6 doit être impérativement être faite sur ``esg-data1`` 

Lancement de la génération des mapfiles :

.. code-block:: shell-session

	$ ssh esg-data1
	$ cd /home/esgpub
	$ ./prep_cmip6.sh

Le script ``prep_cmip6.sh`` (situé sur le HOME de esg-data1) va automatiquement *consommer* les données présentes dans le dépôt CMIP6, mettre les données à la DRS dans le répertoire ``data`` :

.. code-block:: text

	/data/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2

et généner les mapfiles dans le répertoire ``mapfiles`` :

.. code-block:: text

	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2


3.Vérification que la génération des mapfiles s'est bien passée
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

Une fois les mapfiles générés, il faut vérifier que le répertoire de dépôt est bien vide et, le cas échéant, supprimer le fichier ``ok``

.. code-block:: shell-session

	$ ssh esg-data1
	$ cd /data/cnrm/depot/CMIP6
	$ rm ok

Et également contrôler que le nombre de datasets

.. code-block:: shell-session

	$ cd /data/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2
	$ find */* -maxdepth 0 -type d -ctime -7 |wc -l
	6

Correspond au nombre de mapfiles :

.. code-block:: shell-session

	$ ssh esg-data1
	$ cd /mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2
	$ find . -name "*.map*" -ctime -7 |wc -l
	6

.. note::

 	On effectue ici les contrôles sur les fichiers de mapfiles et répertoires data crées il y a moins de 7 jours, car cette opération intervient plus d'une semaine après la dernière. Ce sera bien sûr à adapter au cas par cas.


4. Publication
++++++++++++++

Pour publier l'ensemble de ces 6 nouveaux datasets, on commence par créer la liste des mapfiles à publier (là encore la règle *moins de 7 jours* à adapter), ``listof_mapfiles.TOPUB`` puis, on va boucler sur cette liste, en extrayant automatiquement le ``<path_to_mapfiles>``, à la granularité du dataset. 


.. code-block:: shell-session

	$ ssh esg1
	$ cd /home/esgpub
	$ find /mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2  -name "*.map*" -ctime -7 > listof_mapfiles.TOPUB
	$ while read map ; do path2map=${map%%/v20180814*} ; echo $path2map ; done < listof_mapfiles.TOPUB
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2/SIday/siconc/gn/v20180814/CMIP6.CMIP.CNRM-CERFACS.CNRM-CM6-1.piControl.r1i1p1f2.SIday.siconc.gn.v20180814.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2/SImon/siconc/gn/v20180814/CMIP6.CMIP.CNRM-CERFACS.CNRM-CM6-1.piControl.r1i1p1f2.SImon.siconc.gn.v20180814.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2/SImon/siextentn/gn/v20180814/CMIP6.CMIP.CNRM-CERFACS.CNRM-CM6-1.piControl.r1i1p1f2.SImon.siextentn.gn.v20180814.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2/SImon/siextents/gn/v20180814/CMIP6.CMIP.CNRM-CERFACS.CNRM-CM6-1.piControl.r1i1p1f2.SImon.siextents.gn.v20180814.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2/SImon/simass/gn/v20180814/CMIP6.CMIP.CNRM-CERFACS.CNRM-CM6-1.piControl.r1i1p1f2.SImon.simass.gn.v20180814.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-CM6-1/piControl/r1i1p1f2/SImon/sivol/gn/v20180814/CMIP6.CMIP.CNRM-CERFACS.CNRM-CM6-1.piControl.r1i1p1f2.SImon.sivol.gn.v20180814.map

.. important::

	La publication se passe obligatoirement sur ``esg1``


.. code-block:: shell-session

	$ ssh esg1
	$ export PROJECT=cmip6 ; while read map ; do path2map=${map%%/v20180814*} ; echo $path2map ; publication.sh $path2map ; [ $? -eq 0 ] && echo $map >> listof_mapfiles.PUB ; done < listof_mapfiles.TOPUB


5. Vérifier que la publication s’est bien passée
++++++++++++++++++++++++++++++++++++++++++++++++

On inspecte les derniers log files en date (pas facile car dans le répertoire ``logs/`` contient les logs à plat de toutes les publications effectuées à ce jour)

.. code-block:: shell-session

	$ ssh esg1
	$ cd /home/esgpub/logs
	$ for f in `find . -maxdepth 1 -name "log.*.3" -ctime -1` ; do grep "Result: SUCCESSFUL" $f ; done |wc -l
	51

Les 6 datasets sont bien ``SUCCESSFUL``.

Il faut parfois attendre 1h ou 2h avant de les voir apparaître sur le portail ESGF/CMIP6: https://esgf-node.ipsl.upmc.fr/search/cmip6-ipsl/. On pourra constater que le nombre de dataset publiés pour cette simulation passe bien de 300 à 306(=300+6).

Si jamais la publication n'a pas fini d'écluser toute la liste ``listof_mapfiles.TOPUB`` pour une raison ou pour une autre (ex. interruption réseau), repérer le dernier dataset publié corretement (dans l'exemple ci-dessous, ``ta_Amon``) :

.. code-block:: shell-session

	$ ssh esg1
	$ cd /home/esgpub/logs
	$ for f in `find . -maxdepth 1 -name "log.*.3" -ctime -1` ; do grep -B 1 "Result: SUCCESSFUL" $f ; done
	INFO       2022-02-17 17:19:21,898 Publishing: CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.sfcWind.gr
	INFO       2022-02-17 17:19:22,432   Result: SUCCESSFUL
	INFO       2022-02-17 17:20:29,241 Publishing: CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.ta.gr
	INFO       2022-02-17 17:20:29,767   Result: SUCCESSFUL

Alors qu'il restait encore 12 datasets à publier après ``ta_Amon`` :

.. code-block:: shell-session

	[...]
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/sbl/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.sbl.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/sfcWind/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.sfcWind.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/ta/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.ta.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/tas/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.tas.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/tasmax/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.tasmax.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/tasmin/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.tasmin.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/tauu/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.tauu.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/tauv/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.tauv.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/ts/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.ts.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/ua/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.ua.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/uas/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.uas.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/va/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.va.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/vas/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.vas.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/wap/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.wap.gr.v20200117.map
	/mapfile/cnrm/CMIP6/CMIP/CNRM-CERFACS/CNRM-ESM2-1/historical/r6i1p1f2/Amon/zg/gr/v20200117/CMIP6.CMIP.CNRM-CERFACS.CNRM-ESM2-1.historical.r6i1p1f2.Amon.zg.gr.v20200117.map

Il faut réitérer la commande de publication en l'appliquant sur cette liste complémentaire, ``listof_mapfiles.TOPUB`` constituée cette fois des seuls 12 derniers mapfiles (de ``tas_Amon`` à ``zg_Amon``).

.. note::

	Cette reprise pourrait être automatisée, mais étant donné que cette publication pour le CNRM est faite au Cerfacs de façon assez ponctuelle, cela n'a pas été jugé utile.