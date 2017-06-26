<h1>Project Introduction</h1>
<p style="font-size: 14px;">   Name: canal [kə'næl]</p>
<p style="font-size: 14px;">   Waterways / pipes / ditches </p>
<p style="font-size: 14px;">   Language: pure java development</p>
<p style="font-size: 14px;">   Positioning: based on database incremental log analysis, to provide incremental data subscriptions & consumption, the current main support for the mysql</p>
<p style="font-size: 14px;">   Keywords: mysql binlog parser / real-time / queue & topic </p>
<p style="font-size: 14px;"> </p>
<h2>working principle</h2>
<p><img width="590" src="http://dl.iteye.com/upload/attachment/0080/3107/c87b67ba-394c-3086-9577-9db05be04c95.jpg" alt="" height="273"></p>
<p>The principle is relatively simple:</p>
<ol>
<li>Canal simulation mysql slave interactive protocol, disguised as mysql slave, mysql master to send the dump agreement</li>
<li>Mysql master received a request to start, to push binary log to the slave (that is, canal)</li>
<li>Canal parse binary log object (original byte stream)
</li>
</ol>

<h1>QuickStart</h1>
See the page for quick start: [[QuickStart]].

<h1>ClientExample</h1>
See the page for quick start: [[ClientExample]].

<h1>AdminGuide</h1>
See the page for admin deploy guide : [[AdminGuide]]

<h1>Version related </h1>
1. Suggested version: 1.0.22
2. Download release package: <a href="https://github.com/alibaba/canal/releases">download</href>
3. Maven dependency 
<pre name="wiki-code" class="java">&lt;dependency&gt;
    &lt;groupId&gt;com.alibaba.otter&lt;/groupId&gt;
    &lt;artifactId&gt;canal.client&lt;/artifactId&gt;
    &lt;version&gt;1.0.22&lt;/version&gt;
&lt;/dependency&gt;</pre>
4. Details of the issues list can be viewed：<a href="http://alibaba.github.io/canal/release.html">ReleaseNotes</href>

<h1>Relevant information: </h1>

* ADC Ali Tech Carnival Share ppt (on google docs, may need to over the wall): <a href="https://docs.google.com/presentation/d/1MkszUPYRDkfVPz9IqOT1LLT5d9tuwde_WC8GZvjaDRg/edit?usp=sharing">ppt download</href>  
* [And Alibaba's RocketMQ with the use](https://github.com/alibaba/RocketMQ)

<h1>How to participate：</h1>

1. Code submit pull request: <a href="https://help.github.com/articles/using-pull-requests">https://help.github.com/articles/using-pull-requests</a>
2. Donation canal and otter current open source version of the development and technical support are spare time support, if the product with a good feeling, but also willing to donate support QQ open source group daily costs, please sweep code:(http://dl2.iteye.com/upload/attachment/0115/1033/5e50dc14-a365-36ac-ae7f-727746bee4d2.png)

--------
<h3>the latest update</h3>
<ol>
<li>Canal qq discussion group has been established, group number: 161559791, welcome to join the technical discussion.</li>
<li>Canal consumer side project open source: Otter (distributed database synchronization system)，<a href="https://github.com/alibaba/otter">address: https://github.com/alibaba/otter</a></li>
</ol>

<pre>
[Job] Alibaba middleware team recruitment JAVA senior engineer 
positions mainly for technical content (non-business sector), Ali middleware for the future system for the future of the students who want to precipitate the 
work is still very helpful workplace: Hangzhou, Beijing can be. Ps. Ali treatment has always been good, interested person can QQ, microblogging private chat. 
Specific recruitment content: https: //job.alibaba.com/zhaopin/position_detail.htm? PositionId = 32666</pre>