<div class="blog_content">
    <div class="iteye-blog-content-contain">
<p style="font-size: 14px;">  </p>
<h1>background</h1>
<p style="font-size: 14px;">   Early, Alibaba B2B companies because of the existence of Hangzhou and the United States dual-room deployment, there is a cross-room synchronization business needs. However, the early database synchronization business, mainly based on the trigger way to obtain incremental changes, but since 2010, the Department of the company began to gradually try to log based on the database analysis, access to incremental changes to synchronize, which derived from the increase The amount of subscription & consumer business, since then opened a new era. Ps. The current internal use of synchronization, has support mysql5.x and oracle part of the version of the log analysis</p>
<p style="font-size: 14px;"> </p>
<p style="font-size: 14px;">Based on log incremental subscriptions & consumer support business:</p>
<ol style="font-size: 14px;">
<li>Database mirroring</li>
<li>Database real-time backup</li>
<li>Multi-level index (seller and buyer each sub-index)</li>
<li>search build</li>
<li>Business cache refresh</li>
<li>Price changes and other important business news</li>
</ol>
<h1>Project Introduction</h1>
<p style="font-size: 14px;">   Name: canal [kə'næl]</p>
<p style="font-size: 14px;">   Waterways / pipes / ditches </p>
<p style="font-size: 14px;">   Language: pure java development</p>
<p style="font-size: 14px;">   Positioning: based on database incremental log analysis, to provide incremental data subscriptions & consumption, the current main support for the mysql</p>
<p style="font-size: 14px;">   Keywords: mysql binlog parser / real-time / queue & topic </p>
<p style="font-size: 14px;"> </p>
<h2>working principle</h2>
<h3 style="font-size: 14px;">Mysql master and backup copy to achieve</h3>
<p><img src="http://dl.iteye.com/upload/attachment/0080/3086/468c1a14-e7ad-3290-9d3d-44ac501a7227.jpg" alt=""><br> From the top, replication is divided into three steps:</p>
<ol>
<li>Master records changes to the binary log (these records are called binary log events, binary log events, can be viewed through show binlog events);</li>
<li> The slave copies the master binary log events to its relay log; </ li>
<li> The slave redo event in the relay log will change the data that reflects itself. </ li>
</ol>
<H3> canal works: </h3>
<p> <img width = "590" src = "http://dl.iteye.com/upload/attachment/0080/3107/c87b67ba-394c-3086-9577-9db05be04c95.jpg" alt = "" height = " 273 "> </p>
<p> The principle is relatively simple: </p>
<ol>
<li> Canal simulation mysql slave interactive protocol, disguised as mysql slave, mysql master to send the dump protocol </li>
<li> mysql master received a request to start, push the binary log to the slave (that is, canal) </li>
<li> canal parse the binary log object (the original byte stream) </li>
</ol>
<h1> architecture </h1>
<p> <img width = "548" src = "http://dl.iteye.com/upload/attachment/0080/3126/49550085-0cd2-32fa-86a6-f676db5b597b.jpg" alt = "" height = " 238 "style =" line-height: 1.5; "> </p>
<font style: Arial, Helvetica, FreeSans, sans-serif; "> Description: </p> </p> </p> </p> </p> </p> <p>
<ul style = "line-height: 1.5; color: # 333333; font-family: Arial, Helvetica, FreeSans, sans-serif;">
<li> The server represents a canal run instance, corresponding to a jvm </li>
<li> instance corresponds to a data queue (1 server corresponds to 1..n instance) </li>
</ul>
<p> instance module: </p>
<ul style = "line-height: 1.5; color: # 333333; font-family: Arial, Helvetica, FreeSans, sans-serif;">
<li> eventParser (data source access, simulated slave protocol and master to interact, protocol resolution) </li>
<li> eventSink (Parser and Store linker for data filtering, processing, distribution) </li>
<li> eventStore </li>
<li> metaManager <incremental> & amp; consumption information manager </li>
</ul>
<h2> knowledge science </h2>
<p style = "font-size: 14px; font-weight: normal; line-height: 21px;"> mysl's Binlay Log </p>
<ul style = "font-size: 14px; font-weight: normal; line-height: 21px;">
<li> <a href="http://dev.mysql.com/doc/refman/5.5/en/binary-log.html"> http://dev.mysql.com/doc/refman/5.5/en /binary-log.html </a> </li>
<li> <a href="http://www.taobaodba.com/html/474_mysqls-binary-log_details.html" style="line-height: 1.5;"> http://www.taobaodba.com/html /474_mysqls-binary-log_details.html </a> </li>
</ul>
<p> Simple point: </p>
<ul>
<li> mysql binlog data format, according to the generated way, mainly divided into: statement-based, row-based, mixed. <br> <pre name = "code" class = "java"> mysql & gt; show variables like 'binlog_format';
+ --------------- + ------- +
Variable_name | Value |
+ --------------- + ------- +
| Binlog_format | ROW |
+ --------------- + ------- +
1 row in set (0.00 sec) </pre>
</li>
</ul>
<p> Currently canal support all models of incremental subscriptions (but with the synchronization, because the statement only sql, no data, can not get the original change log, it is generally recommended for the ROW mode) </p><p></p>
<p> </p>
<h2> EventParser Design </h2>
<p> Approximate process: </p>
<p> <img width = "707" src = "http://dl.iteye.com/upload/attachment/0080/3143/7951c169-f7df-3cb3-aebb-d924f57311cb.jpg" alt = "" height = " 406 "> </p>
<p> The entire parser process can be divided into a few steps: </p>
<ol>
<li> Connection Get the location where the last resolution was successful (if the first time you start, get the initial location or the binlog of the current database) </li>
<li> Connection to establish link, send BINLOG_DUMP instruction <br> // 0. write command number <br> // 1. write 4 bytes bin-log position to start at <br> // 2. write 2 bytes bin-log Flags <br> // 3. write 4 bytes server id of the slave <br> // 4. write bin-log file name </li>
<li> Mysql starts pushing Binaly Log </li>
<li> The received Binaly Log is parsed by Binlog parser, supplementing some specific information <br> // Supplementary field name, field type, primary key information, unsigned type processing </li>
<li> passed to the EventSink module for data storage, is a blocking operation until the storage is successful </li>
<li> Timely record Binaly Log position after storage is successful </li>
</ol>
<p> mysl's Binlay Log Network Protocol: </p>
<p> <img width = "667" src = "http://dl.iteye.com/upload/attachment/0080/3173/638a83ae-3b5c-3f83-9722-2c1912e7cac6.png" alt = "" height = " 352 "> </p>
<p> </p>
<p> Description: </p>
<ul>
<ul>
<li> The protocol 4byte header in the diagram mainly describes the length of the entire binlog network packet. </li>
<li> binlog event structure. For more information, please refer to: <a href="http://forge.mysql.com/wiki/MySQL_Internals_Binary_Log"> http://forge.mysql.com/wiki/MySQL_Internals_Binary_Log </a>
</li>
</ul>
<h2> EventSink design </h2>
<p> <img width = "647" src = "http://dl.iteye.com/upload/attachment/0080/3214/0a2fd671-d6e9-3ed7-b110-6a3b738a3cb0.jpg" alt = "" height = " 240 "> </p>
<p> Description: </p>
<ul>
<li> Data filtering: support for wildcard filter mode, table name, field content, etc. </li>
<li> Data Routing / Distribution: Resolved 1: n (1 parser corresponds to multiple store modes) </li>
<li> Data merge: Resolve n: 1 (multiple parser corresponds to 1 store) </li>
<li> Data processing: Perform additional processing before entering the store, such as join </li>
</ul>
<h3> data 1: n business </h3>
<p> In order to rational use of database resources, the general common business is in accordance with the schema to isolate, and then in the top of the mysql or dao this level, a data source routing, shielding the physical location of the database on the development of the impact of the main Is through cobar / tddl to solve the problem of data source routing. </p>
<p> So, generally a database instance, will deploy multiple schemas, each schema will be concerned by one or more business side </p>
<p> </p>
<h3> data n: 1 business </h3>
<p> Similarly, when a business data size reaches a certain level, it will inevitably involve the level of split and vertical split the problem, for these split data need to be processed, you need to link multiple stores for processing , The consumption of the site will become multiple copies, and the progress of data consumption can not be guaranteed as much as possible. </p>
<p> So, in a certain business scenario, you need to merge the incremental data after the merge processing, such as in accordance with the timestamp / global id sorting merge. </p>
<p> </p>
<h2> EventStore Design </h2>
<ul style = "color: # 333333; font-family: Arial, Helvetica, FreeSans, sans-serif;">
<li style = "line-height: 1.5; margin-bottom: 0px; margin-left: 0px;"> 1. Currently only implemented Memory memory mode, follow-up plan to increase the local file storage, mixed mixed mode </li>
<li style = "line-height: 1.5; margin-bottom: 0px; margin-left: 0px;"> 2. Borrow the Disruptor RingBuffer implementation ideas </li>
</ul>
<p> RingBuffer design: </p>
<p> <img width = "331" src = "http://dl.iteye.com/upload/attachment/0080/3237/063e8480-15c8-3e66-bbd3-9c44def09c8f.jpg" alt = "" height = " 303 "> </p>
<p> defines three cursor </p>
<ul>
<li> Put: The last write position of the Sink module for data storage </li>
<li> Get: The last fetched location for the data subscription. </li>
<li> Ack: The last time the consumer was successful in data consumption </li>
</ul>
<p> learn from the implementation of the RingBuffer implementation of Disruptor, the RingBuffer straight to see: <br> <img width = "620" src = "http://dl.iteye.com/upload/attachment/0080/3239/4f58912d- 7c8e-37de-b7b8-10dd21aa6c22.jpg "alt =" "height =" 165 "> </p>
<p> Implementation Description: </p>
<ul>
<li> Put / Get / Ack cursor is used to increment, using long storage </li>
<li> The get operation of the buffer, by taking over or with the operation. (With operation: cusor & amp; (size - 1), size needs 2 for the index, the efficiency is relatively high) </li>
</ul>
<h2> Instance Design </h2>
<p> <br> <img width = "651" src = "http://dl.iteye.com/upload/attachment/0080/3247/5de1c9af-7798-3d42-bc43-5c54d82c4dbf.jpg" alt = "" Height = "415"> </p>
<p> </ p>
<p> instance represents an actual running data queue, including EventPaser, EventSink, EventStore and other components. </p>
<p> Abstract CanalInstanceGenerator, mainly to consider the configuration of the management: </p>
<ul>
<li> manager: and your own internal web console / manager system docking. (Currently primarily used internally) </li>
<li> spring method: based on the definition of spring xml + properties, build the spring configuration. </li>
</ul>
<h2> Server Design </h2>
<p> <br> <img width = "498" src = "http://dl.iteye.com/upload/attachment/0080/3257/f4df38ba-59e2-398e-b5eb-1bbfbecc0676.jpg" alt = "" Height = "254"> </p>
<p> server represents a canal running instance, in order to facilitate the use of components, specifically abstracted Embeded (embedded) / Netty (network access) of the two implementations </p>
<ul>
<li> Embeded: latency and usability are relatively high requirements, they can hold live related technology (such as failover) </li>
<li> Netty: based on netty package a layer of network protocol, by the canal server to ensure its availability, the use of the pull model, of course, latency will be a little discount, but this also depends on the circumstances. (Ali of the notify and metaq, the typical push / pull model, is also gradually in the pull model to move closer, push the amount of data when there will be some problems) </li>
</ul>
<h2> Incremental Subscription / Consumer Design </h2>
<p> <img width = "427" src = "http://dl.iteye.com/upload/attachment/0080/3297/9d7ed13e-6a86-386d-92f4-852238c475bf.jpg" alt = "" height = " 524 "> </p>
<p> The specific protocol format can be found at: <a href = "https://github.com/alibaba/canal/blob/master/protocol/src/main/java/com/alibaba/otter/canal/protocol/ CanalProtocol.proto "> CanalProtocol.proto </a> </p>
<p> get / ack / rollback protocol description: </p>
<ul>
<li> Message getWithoutAck (int batchSize), allows the specified batchSize, one can get multiple, each time the return of the object Message, contains: a. Batch id unique logo b. Entries specific Data object, corresponding data object format: <a href = "https://github.com/alibaba/canal/blob/master/protocol/src/main/java/com/alibaba/otter/canal/protocol/EntryProtocol. Proto "> EntryProtocol.proto </a>
</li>
<li> void rollback (long batchId), Gu mind, roll back the last get request, re-obtain the data. Submit the batchId based on get to avoid misuse </li>
<li> void ack (long batchId), Gu mind thinking, confirmed that consumption has been successful, notify the server to delete data. Submit the batchId based on get to avoid misuse </li>
</ul>
<p> canal get / ack / rollback protocol and conventional jms protocol is different, allowing get / ack asynchronous processing, such as the call can be repeated several times, followed by asynchronous follow-up order ack / rollback, the project called stream Type api. </p>
<p> Benefits of streaming api design: </p>
<ul>
<li> get / ack asynchronous, to reduce the network delay caused by ack and operating costs (99% of the state are in the normal state, abnormal rollback is individual circumstances, no need to sacrifice the entire performance for individual cases) </li>
<li> get access to data, the business consumption bottlenecks or the need for multi-process / multi-threaded consumption, you can keep polling get data, keep sending tasks later, improve the parallelization. (Author in the actual business A case: business data consumption needs across the United States and China network, so a basic operation in more than 200ms, in order to reduce the delay, so the need for parallelization) </li>
</ul>
<p> Streaming api design: </p>
<p> <img width = "441" src = "http://dl.iteye.com/upload/attachment/0080/3300/7f7986e5-d8c6-3a17-8796-71166e6bc2dc.jpg" alt = "" height = " 277 "> </p>
<ul>
<li> Each time a get operation produces a mark in the meta, the mark mark is incremented to ensure that the mark is unique during the run. </li>
<li> Each get operation, will be in the last mark operation record of the cursor continue to take, if the mark does not exist, then continue to take the last ack cursor </li>
<li> When you execute ack, you need to do a few words in the order of mark ack, can not jump ack. Ack will delete the current mark mark, and the corresponding mark location is updated to last ack cusor </li>
<li> Once an exception occurs, the client can initiate a rollback condition, re-set: delete all the mark, clean up the request request location, the next request will continue from the last ack cursor to take </li>
</ul>
<h3> Data object format: <a href = "https://github.com/alibaba/canal/blob/master/protocol/src/main/java/com/alibaba/otter/canal/protocol/EntryProtocol.proto" Style = "font-size: 14px; line-height: 1.5; color: # bc2a4d; text-decoration: underline;"> EntryProtocol.proto </a>
</h3>
<pre name="code" class="java">Entry
	Header
		logfileName [binlog filename]
		logfileOffset [binlog position]
		executeTime [record the time stamp of change in binlog]
		schemaName [database instance]
		tableName [table name]
		eventType [insert/update/delete type] 
	entryType 	[transaction header BEGIN / transaction end END / data ROWDATA]
	storeValue 	[byte data, expandable, the corresponding type is RowChange]
	
RowChange
	isDdl		[whether it is ddl change operation, such as create table / drop table]
	sql		[specific ddl sql]
	rowDatas	[specific insert / update / delete change data can be multiple, one binlog event events can correspond to multiple changes, such as batch]
		beforeColumns [array of column type]
		afterColumns [array of column type]
		
Column 
	index		[column serial number]
	sqlType		[jdbc type]
	name		[column name]
	isKey		[whether the primary key]
	updated		[has changed]
	isNull		[value is null]
	value		[specific content, note for text]</pre>
<p>Description:</p>
<ul>
<Li> can provide the contents of the field before and after the database changes, for the binlog does not name, isKey and other information to complete </ li>
<Li> can provide ddl change statement </ li>
</ Ul>
<H2> HA mechanism design </ h2>
<P> canal ha is divided into two parts, canal server and canal client corresponding to the corresponding ha to achieve </ p>
<Ul>
<Li> canal server: In order to reduce the request for mysql dump, different server on the instance requirements at the same time only one in the running, the other in the standby state. </ Li>
<Li> canal client: In order to ensure order, an instance at the same time only by a canal client get / ack / rollback operation, otherwise the client can not guarantee the order to receive. </li>
</ul>
<p> The control of the entire HA mechanism is mainly dependent on the several features of the zookeeper, watcher and EPHEMERAL nodes (and session life cycle binding), you can look at my previous zookeeper related articles. </p>
<p> </p>
<p> Canal Server: </p>
<p> <img width = "624" src = "http://dl.iteye.com/upload/attachment/0080/3303/d3202c26-e954-35c0-a319-57604102c57d.jpg" alt = "" height = " 341 "> <br> General steps: </p>
<ol>
When you want to start a canal instance, you first try to start a zookeeper to try to start (to achieve: create EPHEMERAL node, who created the success to allow who to start) <li> </span> /span> </li>
<li> <span style = "line-height: 21px;"> After creating the zookeeper node, the corresponding canal server will start the corresponding canal instance, and the success of the canal instance will be in the standby state </span> </li>
Once the zookeeper found that the node created by canal server A disappears, immediately notify the other canal server again Step 1 of the operation, re-elected a canal server startup instance. <li> <span style = "line-height: 21px; </span> </li>
<li> <span style = "line-height: 21px;"> canal client Each time the connect, will first ask zookeeper who is currently started canal instance, and then establish a link, once the link is not available, will be re- Try connect. </span> </li>
</ol>
</span> </span> <span style = "line-height: 21px;"> EPHEMERAL node </span> <span style = "line-height: 21px;"> The Canal Client is similar to the canal server The way to control. </span> </p>
<p> </p>