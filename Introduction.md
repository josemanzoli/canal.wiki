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
<h2> Server Design </h2><p><br><img width="498" src="http://dl.iteye.com/upload/attachment/0080/3257/f4df38ba-59e2-398e-b5eb-1bbfbecc0676.jpg" alt="" height="254"></p>
<p>server代表了一个canal的运行实例，为了方便组件化使用，特意抽象了Embeded(嵌入式) / Netty(网络访问)的两种实现</p>
<ul>
<li>Embeded :  对latency和可用性都有比较高的要求，自己又能hold住分布式的相关技术(比如failover)</li>
<li>Netty :  基于netty封装了一层网络协议，由canal server保证其可用性，采用的pull模型，当然latency会稍微打点折扣，不过这个也视情况而定。(阿里系的notify和metaq，典型的push/pull模型，目前也逐步的在向pull模型靠拢，push在数据量大的时候会有一些问题) </li>
</ul>
<h2>增量订阅/消费设计</h2>
<p><img width="427" src="http://dl.iteye.com/upload/attachment/0080/3297/9d7ed13e-6a86-386d-92f4-852238c475bf.jpg" alt="" height="524"></p>
<p>具体的协议格式，可参见：<a href="https://github.com/alibaba/canal/blob/master/protocol/src/main/java/com/alibaba/otter/canal/protocol/CanalProtocol.proto">CanalProtocol.proto</a></p>
<p>get/ack/rollback协议介绍：</p>
<ul>
<li>Message getWithoutAck(int batchSize)，允许指定batchSize，一次可以获取多条，每次返回的对象为Message，包含的内容为：<br>a. batch id 唯一标识<br>b. entries 具体的数据对象，对应的数据对象格式：<a href="https://github.com/alibaba/canal/blob/master/protocol/src/main/java/com/alibaba/otter/canal/protocol/EntryProtocol.proto">EntryProtocol.proto</a>
</li>
<li>void rollback(long batchId)，顾命思议，回滚上次的get请求，重新获取数据。基于get获取的batchId进行提交，避免误操作</li>
<li>void ack(long batchId)，顾命思议，确认已经消费成功，通知server删除数据。基于get获取的batchId进行提交，避免误操作</li>
</ul>
<p>canal的get/ack/rollback协议和常规的jms协议有所不同，允许get/ack异步处理，比如可以连续调用get多次，后续异步按顺序提交ack/rollback，项目中称之为流式api. </p>
<p>流式api设计的好处：</p>
<ul>
<li>get/ack异步化，减少因ack带来的网络延迟和操作成本 (99%的状态都是处于正常状态，异常的rollback属于个别情况，没必要为个别的case牺牲整个性能)</li>
<li>get获取数据后，业务消费存在瓶颈或者需要多进程/多线程消费时，可以不停的轮询get数据，不停的往后发送任务，提高并行化.  (作者在实际业务中的一个case：业务数据消费需要跨中美网络，所以一次操作基本在200ms以上，为了减少延迟，所以需要实施并行化)</li>
</ul>
<p>流式api设计：</p>
<p><img width="441" src="http://dl.iteye.com/upload/attachment/0080/3300/7f7986e5-d8c6-3a17-8796-71166e6bc2dc.jpg" alt="" height="277"></p>
<ul>
<li>每次get操作都会在meta中产生一个mark，mark标记会递增，保证运行过程中mark的唯一性</li>
<li>每次的get操作，都会在上一次的mark操作记录的cursor继续往后取，如果mark不存在，则在last ack cursor继续往后取</li>
<li>进行ack时，需要按照mark的顺序进行数序ack，不能跳跃ack. ack会删除当前的mark标记，并将对应的mark位置更新为last ack cusor</li>
<li>一旦出现异常情况，客户端可发起rollback情况，重新置位：删除所有的mark, 清理get请求位置，下次请求会从last ack cursor继续往后取</li>
</ul>
<h3>数据对象格式：<a href="https://github.com/alibaba/canal/blob/master/protocol/src/main/java/com/alibaba/otter/canal/protocol/EntryProtocol.proto" style="font-size: 14px; line-height: 1.5; color: #bc2a4d; text-decoration: underline;">EntryProtocol.proto</a>
</h3>
<pre name="code" class="java">Entry
	Header
		logfileName [binlog文件名]
		logfileOffset [binlog position]
		executeTime [binlog里记录变更发生的时间戳]
		schemaName [数据库实例]
		tableName [表名]
		eventType [insert/update/delete类型]
	entryType 	[事务头BEGIN/事务尾END/数据ROWDATA]
	storeValue 	[byte数据,可展开，对应的类型为RowChange]
	
RowChange
	isDdl		[是否是ddl变更操作，比如create table/drop table]
	sql		[具体的ddl sql]
	rowDatas	[具体insert/update/delete的变更数据，可为多条，1个binlog event事件可对应多条变更，比如批处理]
		beforeColumns [Column类型的数组]
		afterColumns [Column类型的数组]
		
Column 
	index		[column序号]
	sqlType		[jdbc type]
	name		[column name]
	isKey		[是否为主键]
	updated		[是否发生过变更]
	isNull		[值是否为null]
	value		[具体的内容，注意为文本]</pre>
<p>说明：</p>
<ul>
<li>可以提供数据库变更前和变更后的字段内容，针对binlog中没有的name,isKey等信息进行补全</li>
<li>可以提供ddl的变更语句</li>
</ul>
<h2>HA机制设计</h2>
<p>canal的ha分为两部分，canal server和canal client分别有对应的ha实现</p>
<ul>
<li>canal server:  为了减少对mysql dump的请求，不同server上的instance要求同一时间只能有一个处于running，其他的处于standby状态. </li>
<li>canal client: 为了保证有序性，一份instance同一时间只能由一个canal client进行get/ack/rollback操作，否则客户端接收无法保证有序。</li>
</ul>
<p>整个HA机制的控制主要是依赖了zookeeper的几个特性，watcher和EPHEMERAL节点(和session生命周期绑定)，可以看下我之前zookeeper的相关文章。</p>
<p> </p>
<p>Canal Server: </p>
<p><img width="624" src="http://dl.iteye.com/upload/attachment/0080/3303/d3202c26-e954-35c0-a319-57604102c57d.jpg" alt="" height="341"><br>大致步骤：</p>
<ol>
<li><span style="line-height: 21px;">canal server要启动某个canal instance时都先向zookeeper进行一次尝试启动判断  (实现：创建EPHEMERAL节点，谁创建成功就允许谁启动)</span></li>
<li><span style="line-height: 21px;">创建zookeeper节点成功后，对应的canal server就启动对应的canal instance，没有创建成功的canal instance就会处于standby状态</span></li>
<li><span style="line-height: 21px;">一旦zookeeper发现canal server A创建的节点消失后，立即通知其他的canal server再次进行步骤1的操作，重新选出一个canal server启动instance.</span></li>
<li><span style="line-height: 21px;">canal client每次进行connect时，会首先向zookeeper询问当前是谁启动了canal instance，然后和其建立链接，一旦链接不可用，会重新尝试connect.</span></li>
</ol>
<p><span style="line-height: 21px;">Canal Client的方式和canal server方式类似，也是利用zookeeper的抢占</span><span style="line-height: 21px;">EPHEMERAL节点的方式进行控制. </span></p>
<p> </p>