<h1 data-start="330" data-end="419">📘 <strong data-start="335" data-end="417">Day 12 — Dashboards &amp; Visualization: Designing Effective Monitoring Dashboards</strong></h1>
<h3 data-start="420" data-end="475"><em data-start="424" data-end="475">Data is useless until it is visualized correctly.</em></h3>
<hr data-start="477" data-end="480">
<h2 data-start="482" data-end="510">🎯 <strong data-start="488" data-end="510">Learning Objective</strong></h2>
<p data-start="512" data-end="549">By the end of Day 12, you will learn:</p>
<ul data-start="551" data-end="862">
<li data-start="551" data-end="619">
<p data-start="553" data-end="619">How to design <strong data-start="567" data-end="592">actionable dashboards</strong> (not just pretty charts)</p>
</li>
<li data-start="620" data-end="648">
<p data-start="622" data-end="648">Golden Signal dashboards</p>
</li>
<li data-start="649" data-end="667">
<p data-start="651" data-end="667">SLO dashboards</p>
</li>
<li data-start="668" data-end="707">
<p data-start="670" data-end="707">Infra / Application / Business KPIs</p>
</li>
<li data-start="708" data-end="735">
<p data-start="710" data-end="735">Dashboard anti-patterns</p>
</li>
<li data-start="736" data-end="777">
<p data-start="738" data-end="777">Dashboard governance &amp; best practices</p>
</li>
<li data-start="778" data-end="862">
<p data-start="780" data-end="862">Tools like Grafana, Kibana, DataDog, New Relic, Azure Workbooks, GCP, CloudWatch</p>
</li>
</ul>
<p data-start="864" data-end="948">This day transforms monitoring from “data collection” into <strong data-start="923" data-end="947">real decision-making</strong>.</p>
<hr data-start="950" data-end="953">
<h1 data-start="955" data-end="989">1️⃣ What Makes a Good Dashboard?</h1>
<p data-start="991" data-end="1032">A good dashboard must answer 3 questions:</p>
<h3 data-start="1034" data-end="1067">✔ 1. Is the system healthy?</h3>
<h3 data-start="1068" data-end="1102">✔ 2. If not, what is broken?</h3>
<h3 data-start="1103" data-end="1134">✔ 3. How bad is the impact?</h3>
<p data-start="1136" data-end="1224">If your dashboard cannot answer these three questions → it's NOT a monitoring dashboard.</p>
<hr data-start="1226" data-end="1229">
<h1 data-start="1231" data-end="1271">2️⃣ Types of Dashboards You Must Build</h1>
<p data-start="1273" data-end="1336">Observability teams maintain <strong data-start="1302" data-end="1310">five</strong> categories of dashboards.</p>
<hr data-start="1338" data-end="1341">
<h2 data-start="1343" data-end="1387">🟦 <strong data-start="1349" data-end="1387">1. Service / Application Dashboard</strong></h2>
<p data-start="1388" data-end="1419">Shows <em data-start="1394" data-end="1418">health of your service</em>.</p>
<p data-start="1421" data-end="1430">Includes:</p>
<ul data-start="1431" data-end="1565">
<li data-start="1431" data-end="1454">
<p data-start="1433" data-end="1454">Requests per second</p>
</li>
<li data-start="1455" data-end="1469">
<p data-start="1457" data-end="1469">Error rate</p>
</li>
<li data-start="1470" data-end="1497">
<p data-start="1472" data-end="1497">Latency (p50, p95, p99)</p>
</li>
<li data-start="1498" data-end="1512">
<p data-start="1500" data-end="1512">CPU/Memory</p>
</li>
<li data-start="1513" data-end="1527">
<p data-start="1515" data-end="1527">DB latency</p>
</li>
<li data-start="1528" data-end="1549">
<p data-start="1530" data-end="1549">Thread pool usage</p>
</li>
<li data-start="1550" data-end="1565">
<p data-start="1552" data-end="1565">Queue depth</p>
</li>
</ul>
<p data-start="1567" data-end="1622">This is the dashboard engineers check during incidents.</p>
<hr data-start="1624" data-end="1627">
<h2 data-start="1629" data-end="1666">🟧 <strong data-start="1635" data-end="1666">2. Infrastructure Dashboard</strong></h2>
<p data-start="1667" data-end="1674">Covers:</p>
<ul data-start="1675" data-end="1829">
<li data-start="1675" data-end="1688">
<p data-start="1677" data-end="1688">VM health</p>
</li>
<li data-start="1689" data-end="1709">
<p data-start="1691" data-end="1709">Container health</p>
</li>
<li data-start="1710" data-end="1734">
<p data-start="1712" data-end="1734">Node CPU/Memory/Disk</p>
</li>
<li data-start="1735" data-end="1751">
<p data-start="1737" data-end="1751">Pod restarts</p>
</li>
<li data-start="1752" data-end="1774">
<p data-start="1754" data-end="1774">Network saturation</p>
</li>
<li data-start="1775" data-end="1805">
<p data-start="1777" data-end="1805">Load balancer availability</p>
</li>
<li data-start="1806" data-end="1829">
<p data-start="1808" data-end="1829">Autoscaler activity</p>
</li>
</ul>
<p data-start="1831" data-end="1883">Critical for identifying resource saturation issues.</p>
<hr data-start="1885" data-end="1888">
<h2 data-start="1890" data-end="1922">🟩 <strong data-start="1896" data-end="1922">3. SLO / SLI Dashboard</strong></h2>
<p data-start="1923" data-end="1941">Used by SRE teams.</p>
<p data-start="1943" data-end="1949">Shows:</p>
<ul data-start="1950" data-end="2103">
<li data-start="1950" data-end="1994">
<p data-start="1952" data-end="1994">SLI (availability, latency, correctness)</p>
</li>
<li data-start="1995" data-end="2021">
<p data-start="1997" data-end="2021">SLO target (% success)</p>
</li>
<li data-start="2022" data-end="2060">
<p data-start="2024" data-end="2060">Error budget (remaining vs burned)</p>
</li>
<li data-start="2061" data-end="2103">
<p data-start="2063" data-end="2103">Burn rate (short-window &amp; long-window)</p>
</li>
</ul>
<p data-start="2105" data-end="2127">SLO dashboards decide:</p>
<ul data-start="2128" data-end="2233">
<li data-start="2128" data-end="2156">
<p data-start="2130" data-end="2156">When to stop deployments</p>
</li>
<li data-start="2157" data-end="2186">
<p data-start="2159" data-end="2186">When to trigger incidents</p>
</li>
<li data-start="2187" data-end="2233">
<p data-start="2189" data-end="2233">When to declare “error budget burn” events</p>
</li>
</ul>
<hr data-start="2235" data-end="2238">
<h2 data-start="2240" data-end="2275">🟨 <strong data-start="2246" data-end="2275">4. Business KPI Dashboard</strong></h2>
<p data-start="2276" data-end="2302">Observed by product teams.</p>
<p data-start="2304" data-end="2310">Shows:</p>
<ul data-start="2311" data-end="2441">
<li data-start="2311" data-end="2333">
<p data-start="2313" data-end="2333">Daily active users</p>
</li>
<li data-start="2334" data-end="2355">
<p data-start="2336" data-end="2355">Orders per minute</p>
</li>
<li data-start="2356" data-end="2376">
<p data-start="2358" data-end="2376">Revenue per hour</p>
</li>
<li data-start="2377" data-end="2396">
<p data-start="2379" data-end="2396">Conversion rate</p>
</li>
<li data-start="2397" data-end="2417">
<p data-start="2399" data-end="2417">Cart abandonment</p>
</li>
<li data-start="2418" data-end="2441">
<p data-start="2420" data-end="2441">API usage by region</p>
</li>
</ul>
<p data-start="2443" data-end="2491">Observability = technical + business visibility.</p>
<hr data-start="2493" data-end="2496">
<h2 data-start="2498" data-end="2543">🟪 <strong data-start="2504" data-end="2543">5. Executive / Leadership Dashboard</strong></h2>
<p data-start="2544" data-end="2563">High-level summary:</p>
<ul data-start="2565" data-end="2699">
<li data-start="2565" data-end="2581">
<p data-start="2567" data-end="2581">Availability</p>
</li>
<li data-start="2582" data-end="2590">
<p data-start="2584" data-end="2590">MTTR</p>
</li>
<li data-start="2591" data-end="2609">
<p data-start="2593" data-end="2609">Incident count</p>
</li>
<li data-start="2610" data-end="2637">
<p data-start="2612" data-end="2637">Deployment success rate</p>
</li>
<li data-start="2638" data-end="2665">
<p data-start="2640" data-end="2665">Cost of logging/metrics</p>
</li>
<li data-start="2666" data-end="2683">
<p data-start="2668" data-end="2683">System uptime</p>
</li>
<li data-start="2684" data-end="2699">
<p data-start="2686" data-end="2699">SLA reports</p>
</li>
</ul>
<p data-start="2701" data-end="2755">This is used in weekly and monthly leadership reviews.</p>
<hr data-start="2757" data-end="2760">
<h1 data-start="2762" data-end="2813">3️⃣ Golden Signals — Must-Have Dashboard Sections</h1>
<p data-start="2815" data-end="2866">Every system MUST have at least these four signals:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Golden Signal | Meaning | Example
-- | -- | --
Latency | How long requests take | p50, p95, p99
Traffic | Load on the system | RPS, transactions
Errors | Failures | HTTP 5xx, exceptions
Saturation | Resource exhaustion | CPU, memory, queue depth

</div></div>
<p data-start="3176" data-end="3225">These are the foundation of <strong data-start="3204" data-end="3224">SRE dashboarding</strong>.</p>
<hr data-start="3227" data-end="3230">
<h1 data-start="3232" data-end="3278">4️⃣ Visualization Widgets — When to Use What</h1>
<h3 data-start="3280" data-end="3300">📊 Time Series</h3>
<p data-start="3301" data-end="3309">Use for:</p>
<ul data-start="3310" data-end="3359">
<li data-start="3310" data-end="3321">
<p data-start="3312" data-end="3321">Latency</p>
</li>
<li data-start="3322" data-end="3332">
<p data-start="3324" data-end="3332">Errors</p>
</li>
<li data-start="3333" data-end="3340">
<p data-start="3335" data-end="3340">CPU</p>
</li>
<li data-start="3341" data-end="3351">
<p data-start="3343" data-end="3351">Memory</p>
</li>
<li data-start="3352" data-end="3359">
<p data-start="3354" data-end="3359">RPS</p>
</li>
</ul>
<h3 data-start="3361" data-end="3378">📈 Heatmaps</h3>
<p data-start="3379" data-end="3387">Use for:</p>
<ul data-start="3388" data-end="3478">
<li data-start="3388" data-end="3421">
<p data-start="3390" data-end="3421">DB query latency distribution</p>
</li>
<li data-start="3422" data-end="3449">
<p data-start="3424" data-end="3449">Cache hit/miss patterns</p>
</li>
<li data-start="3450" data-end="3478">
<p data-start="3452" data-end="3478">API duration variability</p>
</li>
</ul>
<h3 data-start="3480" data-end="3507">🟩 Single Stat Panels</h3>
<p data-start="3508" data-end="3516">Use for:</p>
<ul data-start="3517" data-end="3607">
<li data-start="3517" data-end="3526">
<p data-start="3519" data-end="3526">SLO %</p>
</li>
<li data-start="3527" data-end="3548">
<p data-start="3529" data-end="3548">Error budget left</p>
</li>
<li data-start="3549" data-end="3565">
<p data-start="3551" data-end="3565">Active users</p>
</li>
<li data-start="3566" data-end="3583">
<p data-start="3568" data-end="3583">Current CPU %</p>
</li>
<li data-start="3584" data-end="3607">
<p data-start="3586" data-end="3607">Current queue depth</p>
</li>
</ul>
<h3 data-start="3609" data-end="3624">🟦 Tables</h3>
<p data-start="3625" data-end="3633">Use for:</p>
<ul data-start="3634" data-end="3733">
<li data-start="3634" data-end="3667">
<p data-start="3636" data-end="3667">Per-pod or per-node breakdown</p>
</li>
<li data-start="3668" data-end="3690">
<p data-start="3670" data-end="3690">Per-region traffic</p>
</li>
<li data-start="3691" data-end="3710">
<p data-start="3693" data-end="3710">Top N endpoints</p>
</li>
<li data-start="3711" data-end="3733">
<p data-start="3713" data-end="3733">Slowest DB queries</p>
</li>
</ul>
<h3 data-start="3735" data-end="3754">🧊 Histograms</h3>
<p data-start="3755" data-end="3763">Use for:</p>
<ul data-start="3764" data-end="3822">
<li data-start="3764" data-end="3775">
<p data-start="3766" data-end="3775">Latency</p>
</li>
<li data-start="3776" data-end="3792">
<p data-start="3778" data-end="3792">Request size</p>
</li>
<li data-start="3793" data-end="3822">
<p data-start="3795" data-end="3822">Memory usage distribution</p>
</li>
</ul>
<h3 data-start="3824" data-end="3845">🔥 Flame Graphs</h3>
<p data-start="3846" data-end="3854">Use for:</p>
<ul data-start="3855" data-end="3903">
<li data-start="3855" data-end="3866">
<p data-start="3857" data-end="3866">Tracing</p>
</li>
<li data-start="3867" data-end="3880">
<p data-start="3869" data-end="3880">Profiling</p>
</li>
<li data-start="3881" data-end="3903">
<p data-start="3883" data-end="3903">CPU usage analysis</p>
</li>
</ul>
<hr data-start="3905" data-end="3908">
<h1 data-start="3910" data-end="3962">5️⃣ Dashboard Layout Blueprint (Industry Standard)</h1>
<p data-start="3964" data-end="4021">Here is a common layout for an <strong data-start="3995" data-end="4020">API service dashboard</strong>:</p>
<pre class="overflow-visible!" data-start="4023" data-end="4502"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[ Availability / Error Budget / Alerts ]
[ Latency: p50 | p90 | p99 ]
[ Traffic: RPS ]
<span class="hljs-section">[ Errors: 4xx, 5xx, timeouts ]
-------------------------------------</span>
[ Upstream dependency latency ]
<span class="hljs-section">[ Downstream dependency latency ]
-------------------------------------</span>
[ CPU | Memory | Disk | Network ]
<span class="hljs-section">[ Queue Depth | Thread Pool | GC Stats ]
-------------------------------------</span>
<span class="hljs-section">[ DB metrics / Cache metrics ]
-------------------------------------</span>
[ Pod-level breakdown table ]
</span></span></code></div></div></pre>
<p data-start="4504" data-end="4547">This layout solves 80%+ incident use cases.</p>
<hr data-start="4549" data-end="4552">
<h1 data-start="4554" data-end="4598">6️⃣ Dashboard Anti-Patterns (Avoid These!)</h1>
<p data-start="4600" data-end="4919">❌ Too many panels (dashboard becomes unreadable)<br data-start="4648" data-end="4651">
❌ No time window alignment<br data-start="4677" data-end="4680">
❌ Missing units (ms, %, MB)<br data-start="4707" data-end="4710">
❌ Missing golden signals<br data-start="4734" data-end="4737">
❌ Mixing infra + app signals randomly<br data-start="4774" data-end="4777">
❌ Using pie charts for monitoring (never do this)<br data-start="4826" data-end="4829">
❌ No thresholds or alert markers<br data-start="4861" data-end="4864">
❌ Text-heavy dashboards<br data-start="4887" data-end="4890">
❌ Panels with no drill-down</p>
<p data-start="4921" data-end="4971">Dashboards should be <strong data-start="4942" data-end="4970">simple, actionable, fast</strong>.</p>
<hr data-start="4973" data-end="4976">
<h1 data-start="4978" data-end="5036">7️⃣ Dashboards Across Different Tooling (Vendor-Neutral)</h1>
<hr data-start="5038" data-end="5041">
<h2 data-start="5043" data-end="5060">🔹 <strong data-start="5049" data-end="5060">Grafana</strong></h2>
<ul data-start="5061" data-end="5184">
<li data-start="5061" data-end="5093">
<p data-start="5063" data-end="5093">Best dashboard tool globally</p>
</li>
<li data-start="5094" data-end="5139">
<p data-start="5096" data-end="5139">Supports Prometheus, Loki, Elastic, Tempo</p>
</li>
<li data-start="5140" data-end="5162">
<p data-start="5142" data-end="5162">Rich visualization</p>
</li>
<li data-start="5163" data-end="5184">
<p data-start="5165" data-end="5184">Alerting built-in</p>
</li>
</ul>
<hr data-start="5186" data-end="5189">
<h2 data-start="5191" data-end="5207">🔹 <strong data-start="5197" data-end="5207">Kibana</strong></h2>
<ul data-start="5208" data-end="5291">
<li data-start="5208" data-end="5239">
<p data-start="5210" data-end="5239">Best for log visualizations</p>
</li>
<li data-start="5240" data-end="5262">
<p data-start="5242" data-end="5262">Advanced filtering</p>
</li>
<li data-start="5263" data-end="5291">
<p data-start="5265" data-end="5291">Great for top-N analysis</p>
</li>
</ul>
<hr data-start="5293" data-end="5296">
<h2 data-start="5298" data-end="5315">🔹 <strong data-start="5304" data-end="5315">Datadog</strong></h2>
<ul data-start="5316" data-end="5384">
<li data-start="5316" data-end="5342">
<p data-start="5318" data-end="5342">Best SaaS dashboarding</p>
</li>
<li data-start="5343" data-end="5359">
<p data-start="5345" data-end="5359">Auto-widgets</p>
</li>
<li data-start="5360" data-end="5384">
<p data-start="5362" data-end="5384">Drag-and-drop panels</p>
</li>
</ul>
<hr data-start="5386" data-end="5389">
<h2 data-start="5391" data-end="5416">🔹 <strong data-start="5397" data-end="5416">Azure Workbooks</strong></h2>
<ul data-start="5417" data-end="5520">
<li data-start="5417" data-end="5463">
<p data-start="5419" data-end="5463">Best native Azure monitoring visualization</p>
</li>
<li data-start="5464" data-end="5489">
<p data-start="5466" data-end="5489">Dynamic queries (KQL)</p>
</li>
<li data-start="5490" data-end="5520">
<p data-start="5492" data-end="5520">Great for dashboards + RCA</p>
</li>
</ul>
<hr data-start="5522" data-end="5525">
<h2 data-start="5527" data-end="5564">🔹 <strong data-start="5533" data-end="5564">CloudWatch Dashboards (AWS)</strong></h2>
<ul data-start="5565" data-end="5625">
<li data-start="5565" data-end="5580">
<p data-start="5567" data-end="5580">Lightweight</p>
</li>
<li data-start="5581" data-end="5597">
<p data-start="5583" data-end="5597">Metric-based</p>
</li>
<li data-start="5598" data-end="5625">
<p data-start="5600" data-end="5625">Good for infra insights</p>
</li>
</ul>
<hr data-start="5627" data-end="5630">
<h2 data-start="5632" data-end="5662">🔹 <strong data-start="5638" data-end="5662">GCP Cloud Monitoring</strong></h2>
<ul data-start="5663" data-end="5718">
<li data-start="5663" data-end="5686">
<p data-start="5665" data-end="5686">Built-in dashboards</p>
</li>
<li data-start="5687" data-end="5718">
<p data-start="5689" data-end="5718">Strong integration with GKE</p>
</li>
</ul>
<hr data-start="5720" data-end="5723">
<h1 data-start="5725" data-end="5771">8️⃣ Best Practices for Production Dashboards</h1>
<p data-start="5773" data-end="6067">✔ Keep dashboards simple<br data-start="5797" data-end="5800">
✔ Use consistent colors (green=OK, red=Fail)<br data-start="5844" data-end="5847">
✔ Left → High-level<br data-start="5866" data-end="5869">
✔ Right → Detailed<br data-start="5887" data-end="5890">
✔ Top → Golden Signals<br data-start="5912" data-end="5915">
✔ Bottom → Infra / Dependencies<br data-start="5946" data-end="5949">
✔ Add drill-down links<br data-start="5971" data-end="5974">
✔ Use thresholds<br data-start="5990" data-end="5993">
✔ Show last deployment timestamp<br data-start="6025" data-end="6028">
✔ Limit charts to 10–15 per dashboard</p>
<hr data-start="6069" data-end="6072">
<h1 data-start="6074" data-end="6102">9️⃣ Hands-On Labs (Day 12)</h1>
<hr data-start="6104" data-end="6107">
<h2 data-start="6109" data-end="6164">🔧 Lab 1 — Build a Golden Signal Dashboard (Grafana)</h2>
<p data-start="6166" data-end="6173">Panels:</p>
<ul data-start="6174" data-end="6231">
<li data-start="6174" data-end="6189">
<p data-start="6176" data-end="6189">p95 latency</p>
</li>
<li data-start="6190" data-end="6204">
<p data-start="6192" data-end="6204">Error rate</p>
</li>
<li data-start="6205" data-end="6212">
<p data-start="6207" data-end="6212">RPS</p>
</li>
<li data-start="6213" data-end="6231">
<p data-start="6215" data-end="6231">CPU saturation</p>
</li>
</ul>
<hr data-start="6233" data-end="6236">
<h2 data-start="6238" data-end="6292">🔧 Lab 2 — Build a Pod-Level Dashboard (Kubernetes)</h2>
<p data-start="6294" data-end="6300">Query:</p>
<pre class="overflow-visible!" data-start="6301" data-end="6372"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>sum(rate(container_cpu_usage_seconds_total[5m])) by (pod)
</span></code></div></div></pre>
<hr data-start="6374" data-end="6377">
<h2 data-start="6379" data-end="6421">🔧 Lab 3 — Build a Dependency Dashboard</h2>
<ul data-start="6423" data-end="6499">
<li data-start="6423" data-end="6440">
<p data-start="6425" data-end="6440">Redis latency</p>
</li>
<li data-start="6441" data-end="6455">
<p data-start="6443" data-end="6455">DB latency</p>
</li>
<li data-start="6456" data-end="6480">
<p data-start="6458" data-end="6480">External API latency</p>
</li>
<li data-start="6481" data-end="6499">
<p data-start="6483" data-end="6499">Cache hit rate</p>
</li>
</ul>
<hr data-start="6501" data-end="6504">
<h2 data-start="6506" data-end="6542">🔧 Lab 4 — Build an SLO Dashboard</h2>
<ul data-start="6544" data-end="6639">
<li data-start="6544" data-end="6564">
<p data-start="6546" data-end="6564">SLI success rate</p>
</li>
<li data-start="6565" data-end="6597">
<p data-start="6567" data-end="6597">Burn rate (5m, 30m, 6h, 24h)</p>
</li>
<li data-start="6598" data-end="6624">
<p data-start="6600" data-end="6624">Error budget remaining</p>
</li>
<li data-start="6625" data-end="6639">
<p data-start="6627" data-end="6639">Violations</p>
</li>
</ul>
<hr data-start="6641" data-end="6644">
<h1 data-start="6646" data-end="6704">🔟 Real-World Example (How Bad Dashboards Cause Outages)</h1>
<h3 data-start="6706" data-end="6719">Scenario:</h3>
<p data-start="6720" data-end="6751">Latency spike during peak hour.</p>
<p data-start="6753" data-end="6767">Old dashboard:</p>
<ul data-start="6768" data-end="6870">
<li data-start="6768" data-end="6789">
<p data-start="6770" data-end="6789">CPU, memory, disk</p>
</li>
<li data-start="6790" data-end="6800">
<p data-start="6792" data-end="6800">No p99</p>
</li>
<li data-start="6801" data-end="6826">
<p data-start="6803" data-end="6826">No dependency latency</p>
</li>
<li data-start="6827" data-end="6844">
<p data-start="6829" data-end="6844">No DB metrics</p>
</li>
<li data-start="6845" data-end="6870">
<p data-start="6847" data-end="6870">No deployment markers</p>
</li>
</ul>
<p data-start="6872" data-end="6879">Result:</p>
<ul data-start="6880" data-end="6905">
<li data-start="6880" data-end="6905">
<p data-start="6882" data-end="6905">Took 90 minutes for RCA</p>
</li>
</ul>
<p data-start="6907" data-end="6938">New dashboard (after redesign):</p>
<ul data-start="6939" data-end="7056">
<li data-start="6939" data-end="6954">
<p data-start="6941" data-end="6954">p99 latency</p>
</li>
<li data-start="6955" data-end="6979">
<p data-start="6957" data-end="6979">API dependency stats</p>
</li>
<li data-start="6980" data-end="7007">
<p data-start="6982" data-end="7007">Error budget burn graph</p>
</li>
<li data-start="7008" data-end="7036">
<p data-start="7010" data-end="7036">Recent deployment marker</p>
</li>
<li data-start="7037" data-end="7056">
<p data-start="7039" data-end="7056">Pod-level table</p>
</li>
</ul>
<p data-start="7058" data-end="7082">RCA took <strong data-start="7067" data-end="7081">10 minutes</strong>.</p>
<p data-start="7084" data-end="7102">Dashboards matter.</p>
<hr data-start="7104" data-end="7107">
<h1 data-start="7109" data-end="7146">1️⃣1️⃣ Interview Questions (Day 12)</h1>
<hr data-start="7148" data-end="7151">
<h2 data-start="7153" data-end="7164">Beginner</h2>
<ul data-start="7165" data-end="7300">
<li data-start="7165" data-end="7193">
<p data-start="7167" data-end="7193">What are golden signals?</p>
</li>
<li data-start="7194" data-end="7224">
<p data-start="7196" data-end="7224">Why do we need dashboards?</p>
</li>
<li data-start="7225" data-end="7300">
<p data-start="7227" data-end="7300">What is the difference between a service dashboard and infra dashboard?</p>
</li>
</ul>
<hr data-start="7302" data-end="7305">
<h2 data-start="7307" data-end="7322">Intermediate</h2>
<ul data-start="7323" data-end="7460">
<li data-start="7323" data-end="7362">
<p data-start="7325" data-end="7362">How do you design an SLO dashboard?</p>
</li>
<li data-start="7363" data-end="7420">
<p data-start="7365" data-end="7420">What widgets do you use for latency vs CPU vs errors?</p>
</li>
<li data-start="7421" data-end="7460">
<p data-start="7423" data-end="7460">How do you avoid dashboard clutter?</p>
</li>
</ul>
<hr data-start="7462" data-end="7465">
<h2 data-start="7467" data-end="7476">Senior</h2>
<ul data-start="7477" data-end="7628">
<li data-start="7477" data-end="7533">
<p data-start="7479" data-end="7533">How do you design dashboards for 100+ microservices?</p>
</li>
<li data-start="7534" data-end="7587">
<p data-start="7536" data-end="7587">Why should dashboards include deployment markers?</p>
</li>
<li data-start="7588" data-end="7628">
<p data-start="7590" data-end="7628">Explain drill-down dashboard design.</p>
</li>
</ul>
<hr data-start="7630" data-end="7633">
<h2 data-start="7635" data-end="7647">Architect</h2>
<ul data-start="7648" data-end="7838">
<li data-start="7648" data-end="7704">
<p data-start="7650" data-end="7704">Define dashboard governance for a global enterprise.</p>
</li>
<li data-start="7705" data-end="7768">
<p data-start="7707" data-end="7768">How do you standardize dashboards across engineering teams?</p>
</li>
<li data-start="7769" data-end="7838">
<p data-start="7771" data-end="7838">How do you evaluate which metrics belong in dashboards vs alerts?</p>
</li>
</ul>
<hr data-start="7840" data-end="7843">
<h1 data-start="7845" data-end="7869">📝 Your Learning Notes</h1>
<pre class="overflow-visible!" data-start="7871" data-end="8028"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Dashboards I want </span><span><span class="hljs-keyword">to</span></span><span> improve:
Golden signals I need </span><span><span class="hljs-keyword">to</span></span><span> add:
Anti-patterns I need </span><span><span class="hljs-keyword">to</span></span><span> fix:
</span><span><span class="hljs-built_in">New</span></span><span> dashboard layout ideas:
Tools I want </span><span><span class="hljs-keyword">to</span></span><span> experiment </span><span><span class="hljs-keyword">with</span></span><span>:</span></span></code></div></div></pre>