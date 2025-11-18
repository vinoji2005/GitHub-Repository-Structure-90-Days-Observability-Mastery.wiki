<h1 data-start="415" data-end="496">📘 <strong data-start="420" data-end="494">Day 2 — Logs, Metrics, and Traces (The Three Pillars of Observability)</strong></h1>
<h3 data-start="497" data-end="561"><em data-start="501" data-end="561">A deep dive into the core of modern observability systems.</em></h3>
<hr data-start="563" data-end="566">
<h2 data-start="568" data-end="596">🎯 <strong data-start="574" data-end="596">Learning Objective</strong></h2>
<p data-start="597" data-end="608">Understand:</p>
<ul data-start="610" data-end="953">
<li data-start="610" data-end="648">
<p data-start="612" data-end="648">What logs, metrics, and traces are</p>
</li>
<li data-start="649" data-end="697">
<p data-start="651" data-end="697">Why all three are required for observability</p>
</li>
<li data-start="698" data-end="751">
<p data-start="700" data-end="751">How each signal type helps during troubleshooting</p>
</li>
<li data-start="752" data-end="827">
<p data-start="754" data-end="827">How data flows through Azure Monitor, App Insights, Prometheus, Grafana</p>
</li>
<li data-start="828" data-end="875">
<p data-start="830" data-end="875">How to query telemetry using KQL and PromQL</p>
</li>
<li data-start="876" data-end="904">
<p data-start="878" data-end="904">Real enterprise examples</p>
</li>
<li data-start="905" data-end="953">
<p data-start="907" data-end="953">Interview questions for different job levels</p>
</li>
</ul>
<hr data-start="955" data-end="958">
<h1 data-start="960" data-end="1006">1️⃣ <strong data-start="966" data-end="1006">Why Logs, Metrics, and Traces Matter</strong></h1>
<p data-start="1007" data-end="1097">Traditional monitoring focused only on infra metrics like CPU and RAM. Modern systems are:</p>
<ul data-start="1099" data-end="1176">
<li data-start="1099" data-end="1114">
<p data-start="1101" data-end="1114">Distributed</p>
</li>
<li data-start="1115" data-end="1132">
<p data-start="1117" data-end="1132">Containerized</p>
</li>
<li data-start="1133" data-end="1149">
<p data-start="1135" data-end="1149">Event-driven</p>
</li>
<li data-start="1150" data-end="1176">
<p data-start="1152" data-end="1176">Microservices-oriented</p>
</li>
</ul>
<p data-start="1178" data-end="1233">This complexity requires deeper, correlated visibility.</p>
<h3 data-start="1235" data-end="1265">The three pillars provide:</h3>
<ul data-start="1267" data-end="1373">
<li data-start="1267" data-end="1295">
<p data-start="1269" data-end="1295"><strong data-start="1269" data-end="1293">Logs → What happened</strong></p>
</li>
<li data-start="1296" data-end="1334">
<p data-start="1298" data-end="1334"><strong data-start="1298" data-end="1332">Metrics → How much / How often</strong></p>
</li>
<li data-start="1335" data-end="1373">
<p data-start="1337" data-end="1373"><strong data-start="1337" data-end="1373">Traces → Where / Why it happened</strong></p>
</li>
</ul>
<p data-start="1375" data-end="1428">Together, they form the <strong data-start="1399" data-end="1427">observability foundation</strong>.</p>
<hr data-start="1430" data-end="1433">
<h1 data-start="1435" data-end="1483">2️⃣ <strong data-start="1441" data-end="1483">Logs — Text Events, Errors, Exceptions</strong></h1>
<p data-start="1484" data-end="1545">Logs capture <strong data-start="1497" data-end="1516">discrete events</strong> happening inside the system.</p>
<h3 data-start="1547" data-end="1563">📌 Examples:</h3>
<ul data-start="1564" data-end="1682">
<li data-start="1564" data-end="1578">
<p data-start="1566" data-end="1578">Exceptions</p>
</li>
<li data-start="1579" data-end="1595">
<p data-start="1581" data-end="1595">API requests</p>
</li>
<li data-start="1596" data-end="1621">
<p data-start="1598" data-end="1621">Function app failures</p>
</li>
<li data-start="1622" data-end="1637">
<p data-start="1624" data-end="1637">SQL timeout</p>
</li>
<li data-start="1638" data-end="1662">
<p data-start="1640" data-end="1662">Kubernetes pod crash</p>
</li>
<li data-start="1663" data-end="1682">
<p data-start="1665" data-end="1682">Security events</p>
</li>
</ul>
<h3 data-start="1684" data-end="1705">✔ Characteristics</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Property | Details
-- | --
Data Type | Text / JSON
Good For | Debugging, application errors
Volume | High
Storage | Log Analytics, Loki, Elasticsearch
Query | KQL, LogQL

</div></div>
<h3 data-start="3541" data-end="3561">A real workflow:</h3>
<ul data-start="3562" data-end="3673">
<li data-start="3562" data-end="3601">
<p data-start="3564" data-end="3601"><strong data-start="3564" data-end="3581">Metric spike:</strong> latency increased</p>
</li>
<li data-start="3602" data-end="3642">
<p data-start="3604" data-end="3642"><strong data-start="3604" data-end="3614">Trace:</strong> shows DB taking 2 seconds</p>
</li>
<li data-start="3643" data-end="3673">
<p data-start="3645" data-end="3673"><strong data-start="3645" data-end="3653">Log:</strong> shows SQL timeout</p>
</li>
</ul>
<p data-start="3675" data-end="3727">This <strong data-start="3680" data-end="3697">triangulation</strong> gives you true observability.</p>
<hr data-start="3729" data-end="3732">
<h1 data-start="3734" data-end="3784">6️⃣ <strong data-start="3740" data-end="3784">Architecture Flow (GitHub Wiki Friendly)</strong></h1>
<pre class="overflow-visible!" data-start="3786" data-end="4201"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-punctuation">[</span></span><span> </span><span><span class="hljs-built_in">Application</span></span><span> </span><span><span class="hljs-operator">/</span></span><span> </span><span><span class="hljs-variable">Container</span></span><span> </span><span><span class="hljs-operator">/</span></span><span> </span><span><span class="hljs-variable">VM</span></span><span> </span><span><span class="hljs-punctuation">]</span></span><span>
               ↓
     ┌───────────────────────────┐
     │      </span><span><span class="hljs-variable">Telemetry</span></span><span> </span><span><span class="hljs-variable">Signals</span></span><span>    │
     │  </span><span><span class="hljs-variable">Logs</span></span><span>    → </span><span><span class="hljs-variable">Data</span></span><span> </span><span><span class="hljs-variable">Collector</span></span><span> │
     │  </span><span><span class="hljs-variable">Metrics</span></span><span> → </span><span><span class="hljs-variable">Time</span></span><span><span class="hljs-operator">-</span></span><span><span class="hljs-built_in">Series</span></span><span> </span><span><span class="hljs-variable">DB</span></span><span> │
     │  </span><span><span class="hljs-variable">Traces</span></span><span>  → </span><span><span class="hljs-built_in">Trace</span></span><span> </span><span><span class="hljs-variable">Store</span></span><span>    │
     └───────────────────────────┘
               ↓
       </span><span><span class="hljs-built_in">Query</span></span><span> </span><span><span class="hljs-variable">Layer</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">KQL</span></span><span> </span><span><span class="hljs-operator">/</span></span><span> </span><span><span class="hljs-variable">PromQL</span></span><span><span class="hljs-punctuation">)</span></span><span>
               ↓
      </span><span><span class="hljs-variable">Dashboards</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">Grafana</span></span><span> </span><span><span class="hljs-operator">/</span></span><span> </span><span><span class="hljs-variable">Azure</span></span><span><span class="hljs-punctuation">)</span></span><span>
               ↓
         </span><span><span class="hljs-variable">Alerts</span></span><span> </span><span><span class="hljs-operator">+</span></span><span> </span><span><span class="hljs-variable">SLO</span></span><span> </span><span><span class="hljs-operator">+</span></span><span> </span><span><span class="hljs-variable">RCA</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4203" data-end="4253">You may add the image version in the wiki as well.</p>
<hr data-start="4255" data-end="4258">
<h1 data-start="4260" data-end="4300">7️⃣ <strong data-start="4266" data-end="4300">Hands-On Labs (Practical Work)</strong></h1>
<h2 data-start="4302" data-end="4337">🔧 <strong data-start="4308" data-end="4337">Lab 1 — Query Logs in KQL</strong></h2>
<p data-start="4338" data-end="4372">Paste this in Azure Log Analytics:</p>
<pre class="overflow-visible!" data-start="4374" data-end="4478"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-kql"><span>AppTraces
| where SeverityLevel &gt; 2
| project TimeGenerated, Message, OperationName
| take 20
</span></code></div></div></pre>
<hr data-start="4480" data-end="4483">
<h2 data-start="4485" data-end="4526">🔧 <strong data-start="4491" data-end="4526">Lab 2 — Query Metrics in PromQL</strong></h2>
<h3 data-start="4528" data-end="4541">Node CPU:</h3>
<pre class="overflow-visible!" data-start="4542" data-end="4592"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>node_cpu_seconds_total{mode!="idle"}
</span></code></div></div></pre>
<h3 data-start="4594" data-end="4611">Pod restarts:</h3>
<pre class="overflow-visible!" data-start="4612" data-end="4666"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>kube_pod_container_status_restarts_total
</span></code></div></div></pre>
<h3 data-start="4668" data-end="4684">API latency:</h3>
<pre class="overflow-visible!" data-start="4685" data-end="4778"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>histogram_quantile(0.95, rate(http_server_request_duration_seconds_bucket[5m]))
</span></code></div></div></pre>
<hr data-start="4780" data-end="4783">
<h2 data-start="4785" data-end="4838">🔧 <strong data-start="4791" data-end="4838">Lab 3 — View Traces in Application Insights</strong></h2>
<p data-start="4839" data-end="4845">Steps:</p>
<ol data-start="4847" data-end="4989">
<li data-start="4847" data-end="4882">
<p data-start="4850" data-end="4882">Go to <strong data-start="4856" data-end="4880">Application Insights</strong></p>
</li>
<li data-start="4883" data-end="4917">
<p data-start="4886" data-end="4917">Select <strong data-start="4893" data-end="4915">Transaction Search</strong></p>
</li>
<li data-start="4918" data-end="4989">
<p data-start="4921" data-end="4933">Filter by:</p>
<ul data-start="4937" data-end="4989">
<li data-start="4937" data-end="4954">
<p data-start="4939" data-end="4954">Duration &gt; 1s</p>
</li>
<li data-start="4958" data-end="4989">
<p data-start="4960" data-end="4989">Operation = GET /api/orders</p>
</li>
</ul>
</li>
</ol>
<p data-start="4991" data-end="5033">You will see each span and total duration.</p>
<hr data-start="5035" data-end="5038">
<h1 data-start="5040" data-end="5082">8️⃣ <strong data-start="5046" data-end="5082">Enterprise Example — Real Outage</strong></h1>
<h3 data-start="5084" data-end="5115">Scenario: Checkout API slow</h3>
<h4 data-start="5117" data-end="5139">Monitoring shows:</h4>
<ul data-start="5140" data-end="5196">
<li data-start="5140" data-end="5154">
<p data-start="5142" data-end="5154">CPU normal</p>
</li>
<li data-start="5155" data-end="5172">
<p data-start="5157" data-end="5172">Memory normal</p>
</li>
<li data-start="5173" data-end="5196">
<p data-start="5175" data-end="5196">No alerts triggered</p>
</li>
</ul>
<h4 data-start="5198" data-end="5223">Observability shows:</h4>
<ul data-start="5224" data-end="5322">
<li data-start="5224" data-end="5270">
<p data-start="5226" data-end="5270">Trace → OrderService → SQL → 2.8 sec delay</p>
</li>
<li data-start="5271" data-end="5295">
<p data-start="5273" data-end="5295">Logs → SQL: deadlock</p>
</li>
<li data-start="5296" data-end="5322">
<p data-start="5298" data-end="5322">Metrics → DB DTU @ 90%</p>
</li>
</ul>
<p data-start="5324" data-end="5364"><strong data-start="5324" data-end="5339">Root cause:</strong> Missing database index</p>
<p data-start="5366" data-end="5419"><strong data-start="5366" data-end="5374">Fix:</strong> Index added → latency drop from 2.8s → 180ms</p>
<hr data-start="5421" data-end="5424">
<h1 data-start="5426" data-end="5460">9️⃣ <strong data-start="5432" data-end="5460">Common Mistakes to Avoid</strong></h1>
<p data-start="5462" data-end="5656">❌ Logging everything (cost explosion)<br data-start="5499" data-end="5502">
❌ Metrics without labels (incomplete)<br data-start="5539" data-end="5542">
❌ Missing correlation IDs<br data-start="5567" data-end="5570">
❌ No tracing in microservices<br data-start="5599" data-end="5602">
❌ Alerts only on CPU/memory<br data-start="5629" data-end="5632">
❌ No sampling strategy</p>
<hr data-start="5658" data-end="5661">
<h1 data-start="5663" data-end="5701">🔟 <strong data-start="5668" data-end="5701">Bonus: Correlation ID Pattern</strong></h1>
<p data-start="5703" data-end="5742">Every request should carry a unique ID:</p>
<pre class="overflow-visible!" data-start="5744" data-end="5776"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">X-Correlation-ID: &lt;GUID&gt;</span></span><span>
</span></span></code></div></div></pre>
<p data-start="5778" data-end="5801">This ID must appear in:</p>
<ul data-start="5803" data-end="5848">
<li data-start="5803" data-end="5811">
<p data-start="5805" data-end="5811">Logs</p>
</li>
<li data-start="5812" data-end="5830">
<p data-start="5814" data-end="5830">Metrics labels</p>
</li>
<li data-start="5831" data-end="5848">
<p data-start="5833" data-end="5848">Trace context</p>
</li>
</ul>
<p data-start="5850" data-end="5890">This is how telemetry becomes connected.</p>
<hr data-start="5892" data-end="5895">
<h1 data-start="5897" data-end="5952">1️⃣1️⃣ <strong data-start="5906" data-end="5952">Interview Questions (Beginner → Architect)</strong></h1>
<hr data-start="5954" data-end="5957">
<h2 data-start="5959" data-end="5979">🎯 Beginner-Level</h2>
<ol data-start="5980" data-end="6156">
<li data-start="5980" data-end="5999">
<p data-start="5983" data-end="5999">What is a log?</p>
</li>
<li data-start="6000" data-end="6022">
<p data-start="6003" data-end="6022">What is a metric?</p>
</li>
<li data-start="6023" data-end="6044">
<p data-start="6026" data-end="6044">What is a trace?</p>
</li>
<li data-start="6045" data-end="6082">
<p data-start="6048" data-end="6082">Example of a time-series metric?</p>
</li>
<li data-start="6083" data-end="6123">
<p data-start="6086" data-end="6123">When would you use logs vs metrics?</p>
</li>
<li data-start="6124" data-end="6156">
<p data-start="6127" data-end="6156">What is structured logging?</p>
</li>
</ol>
<hr data-start="6158" data-end="6161">
<h2 data-start="6163" data-end="6187">🎯 Intermediate-Level</h2>
<ol data-start="6188" data-end="6454">
<li data-start="6188" data-end="6240">
<p data-start="6191" data-end="6240">Why do we need three pillars for observability?</p>
</li>
<li data-start="6241" data-end="6284">
<p data-start="6244" data-end="6284">What is a span in distributed tracing?</p>
</li>
<li data-start="6285" data-end="6341">
<p data-start="6288" data-end="6341">What is the difference between p95 and p99 latency?</p>
</li>
<li data-start="6342" data-end="6374">
<p data-start="6345" data-end="6374">What is metric cardinality?</p>
</li>
<li data-start="6375" data-end="6401">
<p data-start="6378" data-end="6401">What is log sampling?</p>
</li>
<li data-start="6402" data-end="6454">
<p data-start="6405" data-end="6454">How do you correlate logs, metrics, and traces?</p>
</li>
</ol>
<hr data-start="6456" data-end="6459">
<h2 data-start="6461" data-end="6479">🎯 Senior-Level</h2>
<ol data-start="6480" data-end="6696">
<li data-start="6480" data-end="6519">
<p data-start="6483" data-end="6519">Explain tracing for microservices.</p>
</li>
<li data-start="6520" data-end="6559">
<p data-start="6523" data-end="6559">How does Prometheus store metrics?</p>
</li>
<li data-start="6560" data-end="6598">
<p data-start="6563" data-end="6598">How do you optimize logging cost?</p>
</li>
<li data-start="6599" data-end="6645">
<p data-start="6602" data-end="6645">How do you design log retention policies?</p>
</li>
<li data-start="6646" data-end="6696">
<p data-start="6649" data-end="6696">What causes cardinality explosion in metrics?</p>
</li>
</ol>
<hr data-start="6698" data-end="6701">
<h2 data-start="6703" data-end="6724">🎯 Architect-Level</h2>
<ol data-start="6725" data-end="7032">
<li data-start="6725" data-end="6780">
<p data-start="6728" data-end="6780">Design a telemetry pipeline for 500 microservices.</p>
</li>
<li data-start="6781" data-end="6847">
<p data-start="6784" data-end="6847">Describe your approach to building an observability platform.</p>
</li>
<li data-start="6848" data-end="6923">
<p data-start="6851" data-end="6923">How do you unify logs, metrics, and traces in a distributed ecosystem?</p>
</li>
<li data-start="6924" data-end="6980">
<p data-start="6927" data-end="6980">What is your strategy for sampling traces at scale?</p>
</li>
<li data-start="6981" data-end="7032">
<p data-start="6984" data-end="7032">How do you build SLO dashboards using metrics?</p>
</li>
</ol>
<hr data-start="7034" data-end="7037">
<h1 data-start="7039" data-end="7071">1️⃣2️⃣ <strong data-start="7048" data-end="7071">Your Learning Notes</strong></h1>
<p data-start="7072" data-end="7111">(Add this section to encourage readers)</p>
<pre class="overflow-visible!" data-start="7113" data-end="7261"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">Key</span></span><span> things I learned today:
What confused </span><span><span class="hljs-keyword">me</span></span><span> initially:
How logs differ </span><span><span class="hljs-keyword">from</span></span><span> traces:
</span><span><span class="hljs-keyword">Where</span></span><span> metrics help the most:
Concepts I need </span><span><span class="hljs-keyword">to</span></span><span> revise:
</span></span></code></div></div></pre>
<hr data-start="7263" data-end="7266">
<h1 data-start="7268" data-end="7289">📢 <strong data-start="7273" data-end="7289">Next → Day 3</strong></h1>
<p data-start="7290" data-end="7350">👉 <strong data-start="7293" data-end="7350">Golden Signals (Latency, Traffic, Errors, Saturation)</strong></p>