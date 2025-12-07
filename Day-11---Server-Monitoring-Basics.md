<h1 data-start="303" data-end="417">📘 <strong data-start="308" data-end="415">Day 11 — Metrics Deep Dive: Counters, Gauges, Histograms, Summaries, Labels, Aggregations &amp; Cardinality</strong></h1>
<h3 data-start="418" data-end="498"><em data-start="422" data-end="498">Metrics are the backbone of monitoring — but only when designed correctly.</em></h3>
<hr data-start="500" data-end="503">
<h2 data-start="505" data-end="533">🎯 <strong data-start="511" data-end="533">Learning Objective</strong></h2>
<p data-start="535" data-end="577">By the end of Day 11, you will understand:</p>
<ul data-start="579" data-end="987">
<li data-start="579" data-end="643">
<p data-start="581" data-end="643">The 4 core metric types (Counter, Gauge, Histogram, Summary)</p>
</li>
<li data-start="644" data-end="706">
<p data-start="646" data-end="706">Metric labels &amp; cardinality (the most misunderstood topic)</p>
</li>
<li data-start="707" data-end="761">
<p data-start="709" data-end="761">How metrics are collected, aggregated, and queried</p>
</li>
<li data-start="762" data-end="854">
<p data-start="764" data-end="854">Differences between metric storage engines (Prometheus, CloudWatch, Datadog, Azure, GCP)</p>
</li>
<li data-start="855" data-end="904">
<p data-start="857" data-end="904">How to design metrics for dashboards &amp; alerts</p>
</li>
<li data-start="905" data-end="957">
<p data-start="907" data-end="957">Common mistakes (that break production systems!)</p>
</li>
<li data-start="958" data-end="987">
<p data-start="960" data-end="987">Enterprise best practices</p>
</li>
</ul>
<p data-start="989" data-end="1082">After this, you will be able to design metrics <strong data-start="1036" data-end="1081">like a Senior SRE/Observability Architect</strong>.</p>
<hr data-start="1084" data-end="1087">
<h1 data-start="1089" data-end="1112">1️⃣ What Are Metrics?</h1>
<p data-start="1114" data-end="1161">Metrics are <strong data-start="1126" data-end="1160">numeric measurements over time</strong>.</p>
<p data-start="1163" data-end="1172">Examples:</p>
<ul data-start="1173" data-end="1333">
<li data-start="1173" data-end="1186">
<p data-start="1175" data-end="1186">CPU Usage</p>
</li>
<li data-start="1187" data-end="1203">
<p data-start="1189" data-end="1203">Memory Usage</p>
</li>
<li data-start="1204" data-end="1228">
<p data-start="1206" data-end="1228">HTTP Requests/Second</p>
</li>
<li data-start="1229" data-end="1243">
<p data-start="1231" data-end="1243">Error Rate</p>
</li>
<li data-start="1244" data-end="1267">
<p data-start="1246" data-end="1267">Latency Percentiles</p>
</li>
<li data-start="1268" data-end="1283">
<p data-start="1270" data-end="1283">Queue Depth</p>
</li>
<li data-start="1284" data-end="1303">
<p data-start="1286" data-end="1303">Cache Hit Ratio</p>
</li>
<li data-start="1304" data-end="1333">
<p data-start="1306" data-end="1333">Database Connection Count</p>
</li>
</ul>
<p data-start="1335" data-end="1347">Metrics are:</p>
<ul data-start="1348" data-end="1467">
<li data-start="1348" data-end="1363">
<p data-start="1350" data-end="1363">Lightweight</p>
</li>
<li data-start="1364" data-end="1372">
<p data-start="1366" data-end="1372">Fast</p>
</li>
<li data-start="1373" data-end="1382">
<p data-start="1375" data-end="1382">Cheap</p>
</li>
<li data-start="1383" data-end="1407">
<p data-start="1385" data-end="1407">Perfect for alerting</p>
</li>
<li data-start="1408" data-end="1434">
<p data-start="1410" data-end="1434">Perfect for dashboards</p>
</li>
<li data-start="1435" data-end="1467">
<p data-start="1437" data-end="1467">Perfect for detecting trends</p>
</li>
</ul>
<hr data-start="1469" data-end="1472">
<h1 data-start="1474" data-end="1541">2️⃣ The 4 Metric Types (Critical for All Observability Designers)</h1>
<hr data-start="1543" data-end="1546">
<h2 data-start="1548" data-end="1597">🔹 <strong data-start="1554" data-end="1597">1. Counter (Monotonic Increasing Value)</strong></h2>
<p data-start="1599" data-end="1638">A counter <strong data-start="1609" data-end="1625">only goes up</strong>, never down.</p>
<p data-start="1640" data-end="1649">Used for:</p>
<ul data-start="1650" data-end="1773">
<li data-start="1650" data-end="1672">
<p data-start="1652" data-end="1672">Number of requests</p>
</li>
<li data-start="1673" data-end="1693">
<p data-start="1675" data-end="1693">Number of errors</p>
</li>
<li data-start="1694" data-end="1712">
<p data-start="1696" data-end="1712">Bytes received</p>
</li>
<li data-start="1713" data-end="1727">
<p data-start="1715" data-end="1727">Bytes sent</p>
</li>
<li data-start="1728" data-end="1744">
<p data-start="1730" data-end="1744">Cache misses</p>
</li>
<li data-start="1745" data-end="1773">
<p data-start="1747" data-end="1773">Queue messages processed</p>
</li>
</ul>
<p data-start="1775" data-end="1792">Example (PromQL):</p>
<pre class="overflow-visible!" data-start="1793" data-end="1836"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>rate(http_requests_total[1m])
</span></code></div></div></pre>
<p data-start="1838" data-end="1888">Counters reset <strong data-start="1853" data-end="1887">only when the process restarts</strong>.</p>
<hr data-start="1890" data-end="1893">
<h2 data-start="1895" data-end="1942">🔹 <strong data-start="1901" data-end="1942">2. Gauge (Value That Goes Up or Down)</strong></h2>
<p data-start="1944" data-end="1990">A gauge represents a value at a point in time.</p>
<p data-start="1992" data-end="2001">Used for:</p>
<ul data-start="2002" data-end="2101">
<li data-start="2002" data-end="2015">
<p data-start="2004" data-end="2015">CPU usage</p>
</li>
<li data-start="2016" data-end="2032">
<p data-start="2018" data-end="2032">Memory usage</p>
</li>
<li data-start="2033" data-end="2052">
<p data-start="2035" data-end="2052">Active sessions</p>
</li>
<li data-start="2053" data-end="2068">
<p data-start="2055" data-end="2068">Queue depth</p>
</li>
<li data-start="2069" data-end="2084">
<p data-start="2071" data-end="2084">Temperature</p>
</li>
<li data-start="2085" data-end="2101">
<p data-start="2087" data-end="2101">Thread count</p>
</li>
</ul>
<p data-start="2103" data-end="2111">Example:</p>
<pre class="overflow-visible!" data-start="2112" data-end="2150"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>node_memory_Active_bytes
</span></code></div></div></pre>
<p data-start="2152" data-end="2178">Gauges change dynamically.</p>
<hr data-start="2180" data-end="2183">
<h2 data-start="2185" data-end="2234">🔹 <strong data-start="2191" data-end="2232">3. Histogram (Distribution of Values)</strong></h2>
<p data-start="2235" data-end="2274">MOST IMPORTANT metric type for latency.</p>
<p data-start="2276" data-end="2293">Histograms store:</p>
<ul data-start="2294" data-end="2332">
<li data-start="2294" data-end="2314">
<p data-start="2296" data-end="2314">Buckets (ranges)</p>
</li>
<li data-start="2315" data-end="2324">
<p data-start="2317" data-end="2324">Count</p>
</li>
<li data-start="2325" data-end="2332">
<p data-start="2327" data-end="2332">Sum</p>
</li>
</ul>
<p data-start="2334" data-end="2343">Used for:</p>
<ul data-start="2344" data-end="2450">
<li data-start="2344" data-end="2368">
<p data-start="2346" data-end="2368">Latency measurements</p>
</li>
<li data-start="2369" data-end="2385">
<p data-start="2371" data-end="2385">API duration</p>
</li>
<li data-start="2386" data-end="2407">
<p data-start="2388" data-end="2407">DB query duration</p>
</li>
<li data-start="2408" data-end="2424">
<p data-start="2410" data-end="2424">Request size</p>
</li>
<li data-start="2425" data-end="2450">
<p data-start="2427" data-end="2450">CPU load distribution</p>
</li>
</ul>
<p data-start="2452" data-end="2460">Example:</p>
<pre class="overflow-visible!" data-start="2461" data-end="2547"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
</span></code></div></div></pre>
<p data-start="2549" data-end="2603">This is how you calculate <strong data-start="2575" data-end="2582">p95</strong> and <strong data-start="2587" data-end="2594">p99</strong> latency.</p>
<hr data-start="2605" data-end="2608">
<h2 data-start="2610" data-end="2664">🔹 <strong data-start="2616" data-end="2664">4. Summary (Client-Side Percentile Tracking)</strong></h2>
<p data-start="2666" data-end="2686">Summaries calculate:</p>
<ul data-start="2687" data-end="2720">
<li data-start="2687" data-end="2702">
<p data-start="2689" data-end="2702">Percentiles</p>
</li>
<li data-start="2703" data-end="2712">
<p data-start="2705" data-end="2712">Count</p>
</li>
<li data-start="2713" data-end="2720">
<p data-start="2715" data-end="2720">Sum</p>
</li>
</ul>
<p data-start="2722" data-end="2731">But they:</p>
<ul data-start="2732" data-end="2870">
<li data-start="2732" data-end="2772">
<p data-start="2734" data-end="2772">Cannot be aggregated across services</p>
</li>
<li data-start="2773" data-end="2815">
<p data-start="2775" data-end="2815">Are less recommended for microservices</p>
</li>
<li data-start="2816" data-end="2870">
<p data-start="2818" data-end="2870">Are rarely used in large-scale distributed systems</p>
</li>
</ul>
<p data-start="2872" data-end="2939">Histograms &gt; Summaries<br data-start="2894" data-end="2897">
(Especially in microservice architectures)</p>
<hr data-start="2941" data-end="2944">
<h1 data-start="2946" data-end="2996">3️⃣ Labels (Dimensions) — POWERFUL but Dangerous</h1>
<p data-start="2998" data-end="3035">Labels add <strong data-start="3009" data-end="3023">dimensions</strong> to metrics.</p>
<p data-start="3037" data-end="3067">Example metric without labels:</p>
<pre class="overflow-visible!" data-start="3068" data-end="3100"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">http_requests_total</span></span><span> </span><span><span class="hljs-number">1000</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3102" data-end="3114">With labels:</p>
<pre class="overflow-visible!" data-start="3115" data-end="3262"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http_requests_total{method=</span><span><span class="hljs-string">"GET"</span></span><span>, </span><span><span class="hljs-built_in">status</span></span><span>=</span><span><span class="hljs-string">"200"</span></span><span>, region=</span><span><span class="hljs-string">"us-east"</span></span><span>} </span><span><span class="hljs-number">500</span></span><span>
http_requests_total{method=</span><span><span class="hljs-string">"POST"</span></span><span>, </span><span><span class="hljs-built_in">status</span></span><span>=</span><span><span class="hljs-string">"500"</span></span><span>, region=</span><span><span class="hljs-string">"us-east"</span></span><span>} </span><span><span class="hljs-number">30</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3264" data-end="3328">Labels let you slice and filter metrics for dashboards &amp; alerts.</p>
<p data-start="3330" data-end="3404">BUT labels increase <strong data-start="3350" data-end="3365">cardinality</strong> — the # of unique metric combinations.</p>
<hr data-start="3406" data-end="3409">
<h1 data-start="3411" data-end="3465">4️⃣ Cardinality — The #1 Cause of Monitoring Outages</h1>
<p data-start="3467" data-end="3525">Cardinality =<br data-start="3480" data-end="3483">
<strong data-start="3483" data-end="3525"># of metrics × # of label combinations</strong></p>
<p data-start="3527" data-end="3535">Example:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Label | Values
-- | --
status | 200, 400, 500
method | GET, POST
region | us-east, us-west

</div></div>
<p data-start="4477" data-end="4486">Examples:</p>
<h3 data-start="4488" data-end="4504">p95 latency:</h3>
<pre class="overflow-visible!" data-start="4505" data-end="4591"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
</span></code></div></div></pre>
<h3 data-start="4593" data-end="4608">Error rate:</h3>
<pre class="overflow-visible!" data-start="4609" data-end="4711"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>sum(rate(http_requests_total{status=~"5.."}[5m])) 
/ 
sum(rate(http_requests_total[5m]))
</span></code></div></div></pre>
<h3 data-start="4713" data-end="4733">CPU utilization:</h3>
<pre class="overflow-visible!" data-start="4734" data-end="4812"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
</span></code></div></div></pre>
<hr data-start="4814" data-end="4817">
<h1 data-start="4819" data-end="4864">6️⃣ Metric Storage Engines (Vendor-Neutral)</h1>
<hr data-start="4866" data-end="4869">
<h2 data-start="4871" data-end="4888">✔ Prometheus</h2>
<ul data-start="4889" data-end="4988">
<li data-start="4889" data-end="4897">
<p data-start="4891" data-end="4897">Fast</p>
</li>
<li data-start="4898" data-end="4913">
<p data-start="4900" data-end="4913">Lightweight</p>
</li>
<li data-start="4914" data-end="4928">
<p data-start="4916" data-end="4928">Pull-based</p>
</li>
<li data-start="4929" data-end="4988">
<p data-start="4931" data-end="4988">Used with exporters (Node Exporter, Kube-State-Metrics)</p>
</li>
</ul>
<hr data-start="4990" data-end="4993">
<h2 data-start="4995" data-end="5012">✔ CloudWatch</h2>
<ul data-start="5013" data-end="5095">
<li data-start="5013" data-end="5030">
<p data-start="5015" data-end="5030">Fully managed</p>
</li>
<li data-start="5031" data-end="5063">
<p data-start="5033" data-end="5063">No metric cardinality errors</p>
</li>
<li data-start="5064" data-end="5095">
<p data-start="5066" data-end="5095">Cost based on API ingestion</p>
</li>
</ul>
<hr data-start="5097" data-end="5100">
<h2 data-start="5102" data-end="5130">✔ Azure Monitor Metrics</h2>
<ul data-start="5131" data-end="5191">
<li data-start="5131" data-end="5149">
<p data-start="5133" data-end="5149">Near real-time</p>
</li>
<li data-start="5150" data-end="5191">
<p data-start="5152" data-end="5191">Good time-series database performance</p>
</li>
</ul>
<hr data-start="5193" data-end="5196">
<h2 data-start="5198" data-end="5212">✔ Datadog</h2>
<ul data-start="5213" data-end="5268">
<li data-start="5213" data-end="5241">
<p data-start="5215" data-end="5241">High cardinality support</p>
</li>
<li data-start="5242" data-end="5268">
<p data-start="5244" data-end="5268">Expensive but powerful</p>
</li>
</ul>
<hr data-start="5270" data-end="5273">
<h2 data-start="5275" data-end="5302">✔ GCP Cloud Monitoring</h2>
<ul data-start="5303" data-end="5349">
<li data-start="5303" data-end="5349">
<p data-start="5305" data-end="5349">Widely used in Kubernetes GKE environments</p>
</li>
</ul>
<hr data-start="5351" data-end="5354">
<h2 data-start="5356" data-end="5408">✔ ClickHouse / VictoriaMetrics / Thanos / Mimir</h2>
<ul data-start="5409" data-end="5472">
<li data-start="5409" data-end="5448">
<p data-start="5411" data-end="5448">Used for large-scale metric storage</p>
</li>
<li data-start="5449" data-end="5472">
<p data-start="5451" data-end="5472">Very cost-efficient</p>
</li>
</ul>
<hr data-start="5474" data-end="5477">
<h1 data-start="5479" data-end="5527">7️⃣ Common Metric Anti-Patterns (Avoid These!)</h1>
<p data-start="5529" data-end="5805">❌ High cardinality labels (user_id, request_id)<br data-start="5576" data-end="5579">
❌ Creating per-request metrics<br data-start="5609" data-end="5612">
❌ Using Summary metrics in microservices<br data-start="5652" data-end="5655">
❌ Exposing too many metrics<br data-start="5682" data-end="5685">
❌ Scraping huge endpoints<br data-start="5710" data-end="5713">
❌ Logging metrics instead of exporting metrics<br data-start="5759" data-end="5762">
❌ No aggregation (raw metrics everywhere)</p>
<hr data-start="5807" data-end="5810">
<h1 data-start="5812" data-end="5855">8️⃣ Best Practices (Enterprise Standards)</h1>
<h3 data-start="5857" data-end="5896">✔ Use counters for all operations</h3>
<h3 data-start="5897" data-end="5934">✔ Use gauges for resource usage</h3>
<h3 data-start="5935" data-end="5978">✔ Use histograms for latency tracking</h3>
<h3 data-start="5979" data-end="6019">✔ Avoid summaries unless necessary</h3>
<h3 data-start="6020" data-end="6057">✔ Avoid high-cardinality labels</h3>
<h3 data-start="6058" data-end="6090">✔ Keep metrics lightweight</h3>
<h3 data-start="6091" data-end="6119">✔ Add consistent labels:</h3>
<ul data-start="6120" data-end="6175">
<li data-start="6120" data-end="6135">
<p data-start="6122" data-end="6135">environment</p>
</li>
<li data-start="6136" data-end="6146">
<p data-start="6138" data-end="6146">region</p>
</li>
<li data-start="6147" data-end="6163">
<p data-start="6149" data-end="6163">service_name</p>
</li>
<li data-start="6164" data-end="6175">
<p data-start="6166" data-end="6175">version</p>
</li>
</ul>
<h3 data-start="6177" data-end="6235">✔ Export metrics via OpenTelemetry whenever possible</h3>
<h3 data-start="6237" data-end="6286">✔ Build dashboards around <strong data-start="6267" data-end="6285">Golden Signals</strong>:</h3>
<ul data-start="6287" data-end="6336">
<li data-start="6287" data-end="6298">
<p data-start="6289" data-end="6298">Latency</p>
</li>
<li data-start="6299" data-end="6310">
<p data-start="6301" data-end="6310">Traffic</p>
</li>
<li data-start="6311" data-end="6321">
<p data-start="6313" data-end="6321">Errors</p>
</li>
<li data-start="6322" data-end="6336">
<p data-start="6324" data-end="6336">Saturation</p>
</li>
</ul>
<hr data-start="6338" data-end="6341">
<h1 data-start="6343" data-end="6371">9️⃣ Hands-On Labs (Day 11)</h1>
<hr data-start="6373" data-end="6376">
<h2 data-start="6378" data-end="6425">🔧 Lab 1 — Create Histogram Metrics (Python)</h2>
<pre class="overflow-visible!" data-start="6427" data-end="6616"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> prometheus_client </span><span><span class="hljs-keyword">import</span></span><span> Histogram
H = Histogram(</span><span><span class="hljs-string">'request_latency_seconds'</span></span><span>, </span><span><span class="hljs-string">'Latency'</span></span><span>, buckets=[</span><span><span class="hljs-number">0.1</span></span><span>, </span><span><span class="hljs-number">0.3</span></span><span>, </span><span><span class="hljs-number">1.5</span></span><span>, </span><span><span class="hljs-number">5</span></span><span>])

</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">process_request</span></span><span>():
    </span><span><span class="hljs-keyword">with</span></span><span> H.time():
        </span><span><span class="hljs-keyword">pass</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="6618" data-end="6621">
<h2 data-start="6623" data-end="6682">🔧 Lab 2 — Export Metrics to Prometheus from a Flask App</h2>
<pre class="overflow-visible!" data-start="6684" data-end="6977"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> prometheus_client </span><span><span class="hljs-keyword">import</span></span><span> Counter, generate_latest
</span><span><span class="hljs-keyword">from</span></span><span> flask </span><span><span class="hljs-keyword">import</span></span><span> Flask
app = Flask(__name__)

c = Counter(</span><span><span class="hljs-string">'requests_total'</span></span><span>, </span><span><span class="hljs-string">'Total requests'</span></span><span>)

</span><span><span class="hljs-meta">@app.route(<span class="hljs-params"><span class="hljs-string">'/'</span></span></span></span><span>)
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">home</span></span><span>():
    c.inc()
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-string">"OK"</span></span><span>

</span><span><span class="hljs-meta">@app.route(<span class="hljs-params"><span class="hljs-string">'/metrics'</span></span></span></span><span>)
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">metrics</span></span><span>():
    </span><span><span class="hljs-keyword">return</span></span><span> generate_latest(), </span><span><span class="hljs-number">200</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="6979" data-end="6982">
<h2 data-start="6984" data-end="7029">🔧 Lab 3 — Query p95 latency in Prometheus</h2>
<pre class="overflow-visible!" data-start="7031" data-end="7111"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>histogram_quantile(0.95, rate(request_latency_seconds_bucket[5m]))
</span></code></div></div></pre>
<hr data-start="7113" data-end="7116">
<h2 data-start="7118" data-end="7156">🔧 Lab 4 — Detect Cardinality Issue</h2>
<p data-start="7158" data-end="7176">If a metric shows:</p>
<pre class="overflow-visible!" data-start="7177" data-end="7203"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-quote">&gt; 1 million series</span></span><span>
</span></span></code></div></div></pre>
<p data-start="7204" data-end="7238">→ You MUST fix labels immediately.</p>
<hr data-start="7240" data-end="7243">
<h1 data-start="7245" data-end="7294">🔟 Real Example (How Metrics Saved the Company)</h1>
<h3 data-start="7296" data-end="7309">Scenario:</h3>
<p data-start="7310" data-end="7353">Checkout latency increased from 200ms → 2s.</p>
<p data-start="7355" data-end="7370">Metrics showed:</p>
<ul data-start="7371" data-end="7479">
<li data-start="7371" data-end="7391">
<p data-start="7373" data-end="7391">p99 latency huge</p>
</li>
<li data-start="7392" data-end="7414">
<p data-start="7394" data-end="7414">retries increasing</p>
</li>
<li data-start="7415" data-end="7448">
<p data-start="7417" data-end="7448">DB connection pool saturation</p>
</li>
<li data-start="7449" data-end="7479">
<p data-start="7451" data-end="7479">payment-service CPU at 95%</p>
</li>
</ul>
<p data-start="7481" data-end="7532">Root cause:<br>
<strong data-start="7493" data-end="7531">Connection leak in payment-service</strong>.</p>
<p data-start="7534" data-end="7550">Without metrics:</p>
<ul data-start="7551" data-end="7574">
<li data-start="7551" data-end="7574">
<p data-start="7553" data-end="7574">RCA takes 2–3 hours</p>
</li>
</ul>
<p data-start="7576" data-end="7589">With metrics:</p>
<ul data-start="7590" data-end="7614">
<li data-start="7590" data-end="7614">
<p data-start="7592" data-end="7614">RCA takes 10 minutes</p>
</li>
</ul>
<hr data-start="7616" data-end="7619">
<h1 data-start="7621" data-end="7658">1️⃣1️⃣ Interview Questions (Day 11)</h1>
<hr data-start="7660" data-end="7663">
<h2 data-start="7665" data-end="7678">Beginner</h2>
<ul data-start="7679" data-end="7777">
<li data-start="7679" data-end="7718">
<p data-start="7681" data-end="7718">What are the four types of metrics?</p>
</li>
<li data-start="7719" data-end="7752">
<p data-start="7721" data-end="7752">What is a counter vs a gauge?</p>
</li>
<li data-start="7753" data-end="7777">
<p data-start="7755" data-end="7777">What is cardinality?</p>
</li>
</ul>
<hr data-start="7779" data-end="7782">
<h2 data-start="7784" data-end="7801">Intermediate</h2>
<ul data-start="7802" data-end="7938">
<li data-start="7802" data-end="7842">
<p data-start="7804" data-end="7842">Why are histograms used for latency?</p>
</li>
<li data-start="7843" data-end="7898">
<p data-start="7845" data-end="7898">Why are summaries NOT recommended in microservices?</p>
</li>
<li data-start="7899" data-end="7938">
<p data-start="7901" data-end="7938">How do labels increase cardinality?</p>
</li>
</ul>
<hr data-start="7940" data-end="7943">
<h2 data-start="7945" data-end="7956">Senior</h2>
<ul data-start="7957" data-end="8088">
<li data-start="7957" data-end="7995">
<p data-start="7959" data-end="7995">Design metrics for an API service.</p>
</li>
<li data-start="7996" data-end="8047">
<p data-start="7998" data-end="8047">How do you detect metric cardinality explosion?</p>
</li>
<li data-start="8048" data-end="8088">
<p data-start="8050" data-end="8088">Explain rate() vs irate() in PromQL.</p>
</li>
</ul>
<hr data-start="8090" data-end="8093">
<h2 data-start="8095" data-end="8109">Architect</h2>
<ul data-start="8110" data-end="8292">
<li data-start="8110" data-end="8174">
<p data-start="8112" data-end="8174">Build a scalable metric architecture for 1000 microservices.</p>
</li>
<li data-start="8175" data-end="8234">
<p data-start="8177" data-end="8234">Choose Prometheus vs Datadog vs CloudWatch for metrics.</p>
</li>
<li data-start="8235" data-end="8292">
<p data-start="8237" data-end="8292">Define label governance for enterprise observability.</p>
</li>
</ul>
<hr data-start="8294" data-end="8297">
<h1 data-start="8299" data-end="8323">📝 Your Learning Notes</h1>
<pre class="overflow-visible!" data-start="8325" data-end="8508"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Key</span></span><span> </span><span><span class="hljs-variable">metric</span></span><span> </span><span><span class="hljs-variable">types</span></span><span> </span><span><span class="hljs-built_in">I</span></span><span> </span><span><span class="hljs-variable">understood</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-variable">What</span></span><span> </span><span><span class="hljs-variable">cardinality</span></span><span> </span><span><span class="hljs-variable">issues</span></span><span> </span><span><span class="hljs-built_in">I</span></span><span> </span><span><span class="hljs-variable">must</span></span><span> </span><span><span class="hljs-variable">fix</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-built_in">Which</span></span><span> </span><span><span class="hljs-variable">metric</span></span><span> </span><span><span class="hljs-variable">type</span></span><span> </span><span><span class="hljs-built_in">I</span></span><span> </span><span><span class="hljs-variable">want</span></span><span> </span><span><span class="hljs-variable">to</span></span><span> </span><span><span class="hljs-variable">experiment</span></span><span> </span><span><span class="hljs-variable">with</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-variable">My</span></span><span> </span><span><span class="hljs-variable">next</span></span><span> </span><span><span class="hljs-variable">steps</span></span><span> </span><span><span class="hljs-variable">for</span></span><span> </span><span><span class="hljs-variable">implementing</span></span><span> </span><span><span class="hljs-variable">metrics</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-variable">Questions</span></span><span> </span><span><span class="hljs-built_in">I</span></span><span> </span><span><span class="hljs-variable">still</span></span><span> </span><span><span class="hljs-variable">have</span></span><span><span class="hljs-operator">:</span></span></span></code></div></div></pre>