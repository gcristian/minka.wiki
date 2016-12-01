
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link rel="stylesheet" href="https://stackedit.io/res-min/themes/base.css" />
<script type="text/javascript" src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML"></script>
</head>
<body><div class="container"><h2 id="minka-01-documentation"><strong>Minka 0.1   documentation</strong></h2>



<h3 id="integration">Integration</h3>



<pre class="prettyprint"><code class=" hljs xml"><span class="hljs-tag">&lt;<span class="hljs-title">dependency</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-title">groupId</span>&gt;</span>io.tilt.minka<span class="hljs-tag">&lt;/<span class="hljs-title">groupId</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-title">artifactId</span>&gt;</span>minka-server<span class="hljs-tag">&lt;/<span class="hljs-title">artifactId</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-title">version</span>&gt;</span>0.1<span class="hljs-tag">&lt;/<span class="hljs-title">version</span>&gt;</span>
<span class="hljs-tag">&lt;/<span class="hljs-title">dependency</span>&gt;</span></code></pre>



<h3 id="library">Library</h3>

<p>Minka provides a compact API at <code>io.tilt.minka.api</code> to do really few things</p>

<ul>
<li>class <code>DutyBuilder/PalletBuilder</code> to create minka entities wrapping user entities.</li>
<li>class <code>MinkaClient</code> to input CRUD duties &amp; pallets, after first balance.</li>
<li>class <code>Minka</code> to start the server and listen for events.</li>
</ul>

<p>These are the events the client must listen and react to:</p>

<table>
<thead>
<tr>
  <th>event</th>
  <th>required</th>
  <th>entities</th>
  <th>phase</th>
  <th>what for</th>
</tr>
</thead>
<tbody><tr>
  <td><code>load</code></td>
  <td>yes</td>
  <td>pallet, duty</td>
  <td>balance</td>
  <td>input the initial entities to minka, only called at the first balancing phase of a new elected leader.</td>
</tr>
<tr>
  <td><code>capture</code> and <code>release</code></td>
  <td>yes</td>
  <td>pallet, duty</td>
  <td>distribution</td>
  <td>honour IoC contract about taking or discarding the entities to perform a certain action, these are the core events.</td>
</tr>
<tr>
  <td><code>report</code></td>
  <td>yes</td>
  <td>duty</td>
  <td>anytime</td>
  <td>the captured duties, in permanent custody</td>
</tr>
<tr>
  <td><code>update</code> and <code>transfer</code></td>
  <td>no</td>
  <td>pallet, duty</td>
  <td>anytime</td>
  <td>reaction of an entity’s payload update or a transferred message, to an entity previously <em>captured</em>. Entered thru the minka client</td>
</tr>
</tbody></table>


<h5 id="sample-this-loads-a-minka-server-starting-with-1-pallet-with-a-fair-weight-balancer-and-1-duty-weighing-200-when-minka-yields-control-of-the-duty-to-us-we-simply-add-it-to-myduties-set">Sample: this loads a minka server, starting with 1 pallet with a fair weight balancer, and 1 duty weighing 200. When Minka yields control of the duty to us: we simply add it to myDuties set.</h5>

<pre class="prettyprint"><code class="language-java hljs "><span class="hljs-keyword">final</span> Pallet&lt;String&gt; p = PalletBuilder&lt;String&gt;
    builder(<span class="hljs-string">"pal"</span>).with(Balancer.Strategy.FAIR_WEIGHT).build();
<span class="hljs-keyword">final</span> Set&lt;Duty&lt;String&gt;&gt; myDuties = <span class="hljs-keyword">new</span> TreeSet&lt;&gt;();

<span class="hljs-keyword">new</span> Minka&lt;String, String&gt;()
    .onPalletLoad(()-&gt; newHashSet(p))
    .onDutyLoad(()-&gt; newHashSet(DutyBuilder.&lt;String&gt;
        builder(<span class="hljs-string">"aDuty"</span>, <span class="hljs-string">"pal"</span>).with(<span class="hljs-number">200</span>d).build()))
    .onDutyCapture(duties-&gt;myDuties.addAll(duties))
    .onDutyRelease(duties-&gt;myDuties.removeAll(duties))
    .onDutyReport(()-&gt;myDuties)
    .setCapacity(p, <span class="hljs-number">3000</span>d)
    .load();
    <span class="hljs-comment">// and that's all: we're distributed</span></code></pre>



<p>The CRUD operations the client can perform thru: <code>io.tilt.minka.api.MinkaClient</code></p>

<table>
<thead>
<tr>
  <th>method</th>
  <th>action</th>
</tr>
</thead>
<tbody><tr>
  <td>add</td>
  <td>adds a new pallet or duty to the system, in order for a shard to capture it and process it.</td>
</tr>
<tr>
  <td>remove</td>
  <td>remove an existing pallet or duty, for the shard that captured it: to release it.</td>
</tr>
<tr>
  <td>update</td>
  <td>update the pallet or duty payload at the shard held in custody</td>
</tr>
<tr>
  <td>transfer</td>
  <td>send a message to a pallet or duty, at the shard held in custody</td>
</tr>
</tbody></table>


<p><br></p>

<h5 id="sample-that-enters-a-newly-created-duty-to-the-system-on-the-same-existing-pallet-and-removes-the-previous-one">Sample that enters a newly created duty to the system, on the same existing pallet, and removes the previous one.</h5>

<pre class="prettyprint"><code class="language-java hljs ">MinkaClient&lt;String, String&gt; cli = server.getClient();
cli.add(DutyBuilder.&lt;String&gt;builder(<span class="hljs-string">"other"</span>, <span class="hljs-string">"pal"</span>).build());
cli.remove(aDuty);</code></pre>



<h3 id="server-implementation-detail">Server implementation detail</h3>

<p>When we create the server:</p>



<pre class="prettyprint"><code class="language-java hljs "><span class="hljs-keyword">new</span> Minka&lt;String, Integer&gt;(<span class="hljs-string">"localhost:2181/minka"</span>);</code></pre>

<p>Minka starts an embedded tcp server on port 5748, and communicates with other instances of the same host application: to organize distribution and balance of user entities. <br>
</p><center><img src="https://k60.kn3.net/C/D/2/7/F/C/6AC.png" alt="" title=""></center> <br>
The cluster enroles a Leader and its followers. The leader behaviour is composed of cyclic phases that work in order of hierarchy, and each one relies on the one before: <br>
<center><img src="https://k60.kn3.net/C/1/6/E/B/A/4CA.png" alt="" title=""></center><p></p>

<hr>



<h3 id="1-bootstrap">1. Bootstrap</h3>

<p>When we integrate the library into our host application and call <code>load()</code>, triggers the Minka spring context, with all the starting agents.</p>



<pre class="prettyprint"><code class="language-java hljs "><span class="hljs-keyword">new</span> Minka&lt;String, Integer&gt;(<span class="hljs-string">"localhost:2181/minka"</span>)
    .load();</code></pre>

<p></p><center> <br>
<img src="https://k61.kn3.net/C/6/1/9/4/2/E71.png" alt="" title=""> <br>
</center><p></p>

<p>So the <code>bootstrap</code> resolves the current shard’s host address and port, and starts the  <code>broker</code> that will be used for communication. It also starts a <code>scheduler</code> that control agents so they can safety run without interferring in other’s work. Then starts both a <code>follower</code> and a <code>leader</code> process. <br>
The Leader will register itself as a candidate at the <code>zookeeper</code> ensemble, if it wins it will start two agents: <code>proctor</code> and <code>distributor</code>, otherwise it will remain dormant until the last elected leader fails or shutsdown. <br>
The Follower locates the current leader and thru the <code>heartpump</code> sends heartbeats to it.  <br>
It will also start a <code>policies</code> agent to release duties in case the follower ceases to receive clearance from the leader.</p>



<h3 id="2-proctor">2. Proctor</h3>

<p>This phase affects the supplier provided on the following events:</p>



<pre class="prettyprint"><code class="language-java hljs "><span class="hljs-keyword">final</span> Set&lt;Duty&lt;String&gt;&gt; myCapture = <span class="hljs-keyword">new</span> HashSet&lt;&gt;();
server.onDutyReport(()-&gt; myCapture );</code></pre>

<p></p><center> <br>
<img src="https://k60.kn3.net/C/5/6/E/7/D/F68.png" alt="" title=""> <br>
</center> <br>
The follower schedules the <code>heartpump</code> agent to run with a predefined configuration frequency, this creates heartbeats containing information of the shard’s identity, and attached duties reported by the user’s delegate, and send them to the leader thru the <code>Broker</code>. <br>
At the leader, all HB’s passes to a <code>bookkeeper</code> function that analyzes the current cluster state, if there’s a roadmap in progress, if it’s the first HB of a shard, or anything of importance to account it. At first it will add a new Shard entity to the <code>partition table</code>. <br>
When the <code>Proctor</code> agent starts, checks the partition table’s shards and calculates a shard state involving the distance in time between the HBs and a predefined time-window range to rank up the shard, and move it to an ONLINE state, which will make after some periods in that state: to be considered for distribution of duties.<p></p>

<p>All shards starts in the JOINING state at the proctor’s ranking, then go ONLINE, if there’s some communication interruption strong enough it may cause the QUARANTINE status, and in case the shard orderly shutsdown goes to QUITTED, in case the shard ceases to send HBs or the Proctor ceases to see it: goes to OFFLINE. <br>
</p><center> <br>
<img src="https://k60.kn3.net/4/B/1/5/9/C/563.png" alt="" title=""> <br>
</center><p></p>

<p>The lasts states are urecoverables. <br>
If there’re shards in a state different than ONLINE: the phase doesnt moves ahead, but no shard is allowed to stay too much time in a temporal state like JOINING or QUARANTINE.  <br>
When all shards are ONLINE after a number of predefined periods: the phase moves to balancing. In case there’s a roadmap in progress, it goes on even if a shard is not ONLINE.</p>



<h3 id="3-balancer">3. Balancer</h3>

<p></p><center><img src="http://imgh.us/box-balance.svg" alt="" title=""></center><p></p>

<p>The following events occurrs when Minka needs to know the user entities at the first distribution, which happens only once in a leader’s lifetime, and each time a new leader is reelected.</p>



<pre class="prettyprint"><code class="language-java hljs ">ctx.onPalletLoad(()-&gt;...);
ctx.onDutyLoad(()-&gt;...);</code></pre>

<p></p><center><img src="https://k60.kn3.net/B/3/1/0/A/2/B8F.png" alt="" title=""></center><p></p>

<p>The <code>distributor</code> agent checks the <code>cluster state</code> and if all shards are online it proceeds. <br>
It asks the <code>partition master</code> (usually the partition delegate instance) for pallets and duties, which were defined thru <code>Minka::[onPalletLoad(..)|onDutyLoad(..)]</code>, this’s the only moment that both domain entities are loaded and kept in partition table’s custody thru adding them as a CRUD operation, the same one that can be executed thru <code>MinkaClient::add()</code>. <br>
Then an <code>arrangement</code> function reads duties in the <em>Stage</em> (already distributed) and duties in the <em>NextStage</em> (CRUD ones), detects for missing duties (distributed but recorded as absent by the <em>Bookkeeper</em>), detects offline shards (and subsequently dangling duties to be redistributed). <br>
The Arranger traverses all pallets with a <code>Balancer</code> predefined by the user thru the <em>BalancingMetadata</em> set at Pallet creation: with a <em>NextTable</em> composed of the Stage, the NextStage, and a <code>Migrator</code> that can be used to affect distribution process. <br>
All provided Minka balancers will check for the NextTable’s Shards and ShardEntities, and operate the Migrator for overriding shard’s duties, transferring duties between shards, etc. <br>
The Migrator validates every operation to be coherent and applies the changes to a <code>Roadmap</code> element that properly organizes them for the transportation process to be safety and smoothly applied.</p>



<h3 id="4-distributor">4. Distributor</h3>

<p></p><center><img src="http://imgh.us/box-distribution.svg" alt="" title=""></center><p></p>

<p>this phase affects consumers defined on the following events:</p>



<pre class="prettyprint"><code class="language-java hljs ">server.onDutyCapture((d)-&gt;...);
server.onPalletCapture((d)-&gt;...);
server.onDutyRelease((d)-&gt;...);
server.onPalletRelease((d)-&gt;...);</code></pre>

<p>The <code>distributor</code> agent has the <code>roadmap</code> plan already built and starts driving it. <br>
Thru the <code>broker</code> sends all duty detachments to their shard locations. <br>
At the follower, the <code>partition manager</code> invokes the user’s <code>partition delegate</code> to honor the duty contract: release the duties, stop them, kill them, whatever they mean for the host application. <br>
So the <code>heartpump</code> continues to send heartbeats thru the broker: but without those released duties.  <br>
At the leader, the <code>bookkeeper</code> notes the absence as a part of a roadmap plan, after ensuring this is a constant situation, it updates the <code>partition table</code> to reflect the new reality, and moves the roadmap pointer to the next phase: attachments. The same control flow applies for this step. <br>
After both dettachments and attachments steps conclude, the distribution process starts again, at the 3rd balancing phase <br>
</p><center><img src="https://k61.kn3.net/9/1/8/7/A/6/E79.png" alt="" title=""></center><p></p>

<h3 id="project-roadmap">Project Roadmap</h3>

<ol>
<li><code>done</code>: balancing and distribution system</li>
<li><code>done</code>: initial leader’s load of entities from DB and CRUD operations on duties</li>
<li><code>to-do</code>: Raft concensus impl. for own storage with HA and TX CRUD operations on duties*</li>
</ol>

<p>*what does that mean?, Minka has no storage, when the leader is reelected, it needs to reload duties, so the host app. mapped supplier for this event is called, and it must contain all added duties after the first load at the previous leader.</p>

<p>Minka is not about routing http web requests for online realtime responses, but more about keeping a stable number of entities always balanced and available at a cluster of application instances. It’s main weakness now is the lack of a transactional highly-available CRUD process, for which currently relies on the user’s storage for duties. This’s in the roadmap to be released soon.</p></div></body>
</html>