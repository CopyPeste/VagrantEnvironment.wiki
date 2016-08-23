::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
# .oPYo.                       .oPYo.                 o          #
# 8    8                       8    8                 8          #
# 8      .oPYo. .oPYo. o    o o8YooP' .oPYo. .oPYo.  o8P .oPYo.  #
# 8      8    8 8    8 8    8  8      8oooo8 Yb..     8  8oooo8  #
# 8    8 8    8 8    8 8    8  8      8.       'Yb.   8  8.      #
# `YooP' `YooP' 8YooP' `YooP8  8      `Yooo' `YooP'   8  `Yooo'  #
:::.....::.....:8 ....::....8 :..::::::.....::.....:::..::.....:::
::::::::::::::::8 :::::::ooP'.::::::::::::::::::::::::::::::::::::
::::::::::::::::..:::::::...::::::::::::::::::::::::::::::::::::::

INTRODUCTION:
-------------

	CopyPeste est un logiciel capable de rassembler divers outils de recherche
permettant aux utilisateurs d’OpenBSD d’analyser les fichiers présents dans un
système appelé l’arbre des ports. Ce système est un dossier contenant l’ensemble
des sources des projets fonctionnant sur OpenBSD. Le but de ces analyses est de
rechercher des anomalies comme, par exemple, des fichiers dupliqués ou plusieurs
fois la même version d’une même bibliothèque. Nos résultats sont ensuite
transmis aux développeurs responsables de la maintenance de l’arbre des ports
pour qu’ils puissent en permanence améliorer le système.

	OpenBSD étant entièrement développé par des passionnés, nous avons souhaité que
le développement de CopyPeste reste dans la même optique de contribution. Pour
ce faire, notre projet est totalement open source et est développé de manière
modulaire afin que n’importe quel développeur puisse créer et ajouter facilement
son travail.

	CopyPeste a pour vocation de devenir l'outil incontournable dans l'amélioration
des codes sources contenus dans l'arbre des ports.


PREREQUIS:
----------

	Afin de pouvoir executer l'utilitaire et de profiter pleinement de ses
performances, une certaine configuration est requise.
	Il faut donc que l'environnement d'execution respecte les conditions
materielles suivantes :
	   * un processeur quadcore cadencé à 2.30GHz
	   * au minimum 4Go de RAM
	   * au minimum 90Go d'espace disque libre (à réserver à l'arbre des ports
d'OpenBSD)

	Compte tenu des conditions de développement et de tests, il n'est pas garanti
que le programme soit stable sur une architecture autre que x86_64. Cependant,
dans la théorie, CopyPeste devrait aussi être opérationnel sur un environnement
x86.

	Au niveau logiciel, il faut :
	   * un système d'exploitation OpenBSD (que vous pouvez acquerir à cette
adresse : http://www.openbsd.org/ftp.html). La version actuelle du projet est
développée et testée sur la version 5.8, mais serait compatible avec la 5.7 et
la 5.9 (sera prochainement testée).
	   * ruby 2.2
	   * mongodb
	   * une partition de 90Go montée sur /usr (emplacement historiquement réservé
à l'arbre des ports)
