<h1>Manipulation d'une table Hbase avec des commandes Shell</h1>
<p><h3>Nous utiliserons une image Docker avec une version d'HBase afin d'avoir les services (HDFS, ZooKeeper, HMaster, RegionServer) tournantt dans un seul et même conteneur.</h3></p>
<br/>
<ol>
<h2>Lancement du conteneur HBase</h2>
<p><h3>Dans un terminal à l'aide de la commande "docker run"</h3></p>
<img src="captures/lancementConteneurHBase.png">
<br/>
<img src="captures/lancementConteneurHBase.png">
<br/>
<ul>
<li>-d : Pour faire tourner le contenur en arrière-plan</li>
<li>--name : Nommer le conteneur</li>
<li>-p 16010:16010 : Exposition de l'interface web d'HBase sur le port 16010 de notre machine</li>
</ul>
<br/>
<h2>Connexion au Shell de HBase</h2>
<p><h3>Après le démarrage du conteneur, nous lançons un terminal à l'intérieur de celui-ci</h3></p>
<img src="captures/connexionHBase.png">
<br/>
<h2>Connexion au Shell de HBase</h2>
<p><h3>Exécution des commandes de manipulation de table HBase</h3></p>
<ol>
<li>Création de la table users</li>
<br/>
<img src="captures/tableUsers.png">
<br/>
<li>Insertion d'un premier utilisateur (user1)</li>
<br/>
<img src="captures/insertionUser1.png">
<br/>
<img src="captures/interfaceWebTable.png">
<br/>
<li>Insertion d'un 2e utilisateur (user2)</li>
<br/>
<img src="captures/2euser.png">
<br/>
<img src="captures/lesusers.png">
<br/>
<li>Récupération d'une ligne</li>
<br/>
<img src="captures/recuperationUneLigne.png">
<br/>
<li>Scan complet de la table</li>
<br/>
<img src="captures/touslesusers.png">
</ol>
</ol>
