<h2> Description: (mysql initialization) </h2>
<p> a. Canal principle is based on mysql binlog technology, so here must be opened mysql binlog write function, it is recommended to configure the binlog mode for the row. </p> ** Ali cloud RDS account default binlog dump authority , Do not need any permissions or binlog settings, you can skip this step directly **
<pre class = "java" name = "code"> [mysqld]
Log-bin = mysql-bin # add this line ok
Binlog-format = ROW # Select row mode
Server_id = 1 # configuration mysql replaction need to be defined, and canal can not repeat the slaveId </pre>
B. Canal principle is to simulate their own mysql slave, so here must be as mysql slave related authority. </div>
<div class = "iteye-blog-content-contain">
<pre class = "java" name = "code"> CREATE USER canal IDENTIFIED BY 'canal';
GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *. * TO 'canal' @ '%';
- GRANT ALL PRIVILEGES ON *. * TO 'canal' @ '%';
FLUSH PRIVILEGES; </pre>
<p> for existing accounts can be directly through the grant
<h2> Startup steps: </h2>
<p> 1. download canal </p>
<p> Direct download </p>
Visit: <a href="https://github.com/alibaba/canal/releases" target="_blank"> https://github.com/alibaba/canal/releases </a> will list all history Of the release version of the package
Download, such as 1.0.17 version as an example:
<pre name = "code" class = "java"> wget https://github.com/alibaba/canal/releases/download/canal-1.0.17/canal.deployer-1.0.17.tar.gz </pre>
<p> or </p>
<p> compile your own </p>
<pre name = "code" class = "java"> git clone git@github.com: alibaba / canal.git
Cd canal;
Mvn clean install -Dmaven.test.skip -Denv = release </pre>
<p> After compiling, it will generate target / canal.deployer- $ version.tar.gz in the root directory </p>
<p> </p>
<p> 2. Decompress </p>
<pre name = "code" class = "java"> mkdir / tmp / canal
Tar zxvf canal.deployer- $ version.tar.gz -C / tmp / canal </pre>
<p> </p>
<p> After decompression is complete, go to the / tmp / canal directory and see the following structure: </p>
<p> </p>
<pre name = "code" class = "java"> drwxr-xr-x 2 jianghang jianghang 136 2013-02-05 21:51 bin
Drwxr-xr-x 4 jianghang jianghang 160 2013-02-05 21:51 conf
Drwxr-xr-x 2 jianghang jianghang 1.3K 2013-02-05 21:51 lib
Drwxr-xr-x 2 jianghang jianghang 48 2013-02-05 21:29 logs </pre>
<p> </p>
<p> 3. Configure changes </p>
<p> </p>
<p> Application parameters: </p>
<pre name = "code" class = "shell"> vi conf / example / instance.properties </pre>
<pre name = "code" class = "instance.properties"> 
#################################################
## mysql serverId
Canal.instance.mysql.slaveId = 1234

# Position info, need to change their own database information
Canal.instance.master.address = 127.0.0.1:3306
Canal.instance.master.journal.name =
Canal.instance.master.position =
Canal.instance.master.timestamp =

# Canal.instance.standby.address =
# Canal.instance.standby.journal.name =
# Canal.instance.standby.position =
# Canal.instance.standby.timestamp =

# Username / password, need to change their own database information
Canal.instance.dbUsername = canal
Canal.instance.dbPassword = canal
Canal.instance.defaultDatabaseName =
Canal.instance.connectionCharset = UTF-8

# Table regex
Canal.instance.filter.regex =. * \\ .. *

#########################################################################################
</pre>
<p> </p>
<p> </p>
<p> Description: </p>
<ul>
<li> canal.instance.connectionCharset on behalf of the database encoding to correspond to the coding type in java, such as UTF-8, GBK, ISO-8859-1 </li>
</ul>
<p> 4. Ready to start </p>
<p> </p>
<pre name = "code" class = "java"> sh bin / startup.sh </pre>
<p> </p>
<p> 5. View the log </p>
<pre name = "code" class = "java"> vi logs / canal / canal.log </pre>
<pre name = "code" class = "java"> 2013-02-05 22: 45: 27.967 [main] INFO com.alibaba.otter.canal.deployer.CanalLauncher - ## start the canal server.
2013-02-05 22: 45: 28.113 [main] INFO com.alibaba.otter.canal.deployer.CanalController - ## start the canal server [10.1.29.120:11111]
2013-02-05 22: 45: 28.210 [main] INFO com.alibaba.otter.canal.deployer.CanalLauncher - ## the canal server is running now ... </pre>
<p> </p>
<p> Log for specific instance: </p>
<pre name = "code" class = "java"> vi logs / example / example.log </pre>
<pre name = "code" class = "java"> 2013-02-05 22: 50: 45.636 [main] INFO c.a.o.c.i.spring.support.PropertyPlaceholderConfigurer - Loading properties file from class path resource [canal.properties]
2013-02-05 22: 50: 45.641 [main] INFO c.a.o.c.i.spring.support.PropertyPlaceholderConfigurer - Loading properties file from class path resource [example / instance.properties]
2013-02-05 22: 50: 45.803 [main] INFO c.a.otter.canal.instance.spring.CanalInstanceWithSpring - start CannalInstance for 1-example
2013-02-05 22: 50: 45.810 [main] INFO c.a.otter.canal.instance.spring.CanalInstanceWithSpring - start successful .... </pre>
<p> </p>
<p> 6. Close </p>
<pre name = "code" class = "java"> sh bin / stop.sh </pre>
<p> </p>
<p> it's over. </p>
</div>