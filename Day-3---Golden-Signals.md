<h1 data-start="231" data-end="303">📘 <strong data-start="236" data-end="301">Day 3 — Golden Signals (Latency, Traffic, Errors, Saturation)</strong></h1>
<h3 data-start="304" data-end="375"><em data-start="308" data-end="375">The universal SRE model for understanding system health at scale.</em></h3>
<hr data-start="377" data-end="380">
<h2 data-start="382" data-end="412">🖼️ Golden Signals Visual</h2>
<p data-start="413" data-end="441">Use this image in your wiki:</p>
<pre class="overflow-visible!" data-start="443" data-end="524"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>!</span><span><span class="hljs-selector-attr">[Golden Signals]</span></span><span>(A_2D_digital_infographic_showcases_the_Golden_Sign.png)
</span></span></code></div></div></pre>
<hr data-start="526" data-end="529">
<h2 data-start="531" data-end="559">🎯 <strong data-start="537" data-end="559">Learning Objective</strong></h2>
<p data-start="561" data-end="611">By the end of Day 3, you should deeply understand:</p>
<ul data-start="613" data-end="981">
<li data-start="613" data-end="683">
<p data-start="615" data-end="683">The four Golden Signals used globally across SRE and Observability</p>
</li>
<li data-start="684" data-end="742">
<p data-start="686" data-end="742">Why they are more important than CPU/Memory monitoring</p>
</li>
<li data-start="743" data-end="787">
<p data-start="745" data-end="787">How they help detect and prevent outages</p>
</li>
<li data-start="788" data-end="836">
<p data-start="790" data-end="836">How to interpret them in distributed systems</p>
</li>
<li data-start="837" data-end="881">
<p data-start="839" data-end="881">Where they appear in logs/metrics/traces</p>
</li>
<li data-start="882" data-end="925">
<p data-start="884" data-end="925">How to create Golden Signals dashboards</p>
</li>
<li data-start="926" data-end="981">
<p data-start="928" data-end="981">Interview questions for different experience levels</p>
</li>
</ul>
<p data-start="983" data-end="1053">This is a <strong data-start="993" data-end="1011">key foundation</strong> before we move into SLI/SLO/SLA tomorrow.</p>
<hr data-start="1055" data-end="1058">
<h1 data-start="1060" data-end="1094">1️⃣ What Are the Golden Signals?</h1>
<p data-start="1096" data-end="1191">Golden Signals are the <strong data-start="1119" data-end="1148">minimum essential metrics</strong> required to understand a service’s health.</p>
<p data-start="1193" data-end="1232">They apply to <strong data-start="1207" data-end="1220">any stack</strong>, including:</p>
<ul data-start="1234" data-end="1394">
<li data-start="1234" data-end="1248">
<p data-start="1236" data-end="1248">Prometheus</p>
</li>
<li data-start="1249" data-end="1260">
<p data-start="1251" data-end="1260">Grafana</p>
</li>
<li data-start="1261" data-end="1281">
<p data-start="1263" data-end="1281">ELK / OpenSearch</p>
</li>
<li data-start="1282" data-end="1318">
<p data-start="1284" data-end="1318">CloudWatch / Datadog / Dynatrace</p>
</li>
<li data-start="1319" data-end="1351">
<p data-start="1321" data-end="1351">Azure Monitor / App Insights</p>
</li>
<li data-start="1352" data-end="1376">
<p data-start="1354" data-end="1376">GCP Cloud Monitoring</p>
</li>
<li data-start="1377" data-end="1394">
<p data-start="1379" data-end="1394">OpenTelemetry</p>
</li>
</ul>
<p data-start="1396" data-end="1414">The 4 signals are:</p>
<ol data-start="1416" data-end="1634">
<li data-start="1416" data-end="1473">
<p data-start="1419" data-end="1473"><strong data-start="1419" data-end="1430">Latency</strong> — How long it takes to process a request</p>
</li>
<li data-start="1474" data-end="1526">
<p data-start="1477" data-end="1526"><strong data-start="1477" data-end="1488">Traffic</strong> — How much load the system receives</p>
</li>
<li data-start="1527" data-end="1567">
<p data-start="1530" data-end="1567"><strong data-start="1530" data-end="1540">Errors</strong> — How many requests fail</p>
</li>
<li data-start="1568" data-end="1634">
<p data-start="1571" data-end="1634"><strong data-start="1571" data-end="1585">Saturation</strong> — How “full” the system is (resource pressure)</p>
</li>
</ol>
<p data-start="1636" data-end="1730">These work for APIs, microservices, serverless, databases, queues, and any distributed system.</p>
<hr data-start="1732" data-end="1735">
<h1 data-start="1737" data-end="1779">2️⃣ <strong data-start="1743" data-end="1779">Latency — How long does it take?</strong></h1>
<p data-start="1781" data-end="1816">Latency measures <strong data-start="1798" data-end="1815">response time</strong>.</p>
<p data-start="1818" data-end="1827">Examples:</p>
<ul data-start="1828" data-end="1969">
<li data-start="1828" data-end="1849">
<p data-start="1830" data-end="1849">API response time</p>
</li>
<li data-start="1850" data-end="1881">
<p data-start="1852" data-end="1881">p95 latency of microservice</p>
</li>
<li data-start="1882" data-end="1909">
<p data-start="1884" data-end="1909">Database query duration</p>
</li>
<li data-start="1910" data-end="1937">
<p data-start="1912" data-end="1937">Queue processing delays</p>
</li>
<li data-start="1938" data-end="1969">
<p data-start="1940" data-end="1969">Function execution duration</p>
</li>
</ul>
<h3 data-start="1971" data-end="2009">⚠️ IMPORTANT: Percentiles matter</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Percentile | Meaning
-- | --
p50 | Typical user
p95 | Slower users
p99 | Edge cases / performance tail

</div></div>
<p data-start="2159" data-end="2208">Averages hide problems — percentiles reveal them.</p>
<hr data-start="2210" data-end="2213">
<h1 data-start="2215" data-end="2249">3️⃣ <strong data-start="2221" data-end="2249">Traffic — How much load?</strong></h1>
<p data-start="2251" data-end="2298">Traffic measures the <strong data-start="2272" data-end="2282">demand</strong> on your system.</p>
<p data-start="2300" data-end="2309">Examples:</p>
<ul data-start="2310" data-end="2453">
<li data-start="2310" data-end="2339">
<p data-start="2312" data-end="2339">Requests per second (RPS)</p>
</li>
<li data-start="2340" data-end="2373">
<p data-start="2342" data-end="2373">Transactions per second (TPS)</p>
</li>
<li data-start="2374" data-end="2405">
<p data-start="2376" data-end="2405">Kafka/EH queue message rate</p>
</li>
<li data-start="2406" data-end="2429">
<p data-start="2408" data-end="2429">Concurrent sessions</p>
</li>
<li data-start="2430" data-end="2453">
<p data-start="2432" data-end="2453">Data ingestion rate</p>
</li>
</ul>
<p data-start="2455" data-end="2495">A sudden traffic spike can cascade into:</p>
<ul data-start="2496" data-end="2576">
<li data-start="2496" data-end="2512">
<p data-start="2498" data-end="2512">High latency</p>
</li>
<li data-start="2513" data-end="2530">
<p data-start="2515" data-end="2530">Queue buildup</p>
</li>
<li data-start="2531" data-end="2556">
<p data-start="2533" data-end="2556">Increased error rates</p>
</li>
<li data-start="2557" data-end="2576">
<p data-start="2559" data-end="2576">System overload</p>
</li>
</ul>
<hr data-start="2578" data-end="2581">
<h1 data-start="2583" data-end="2618">4️⃣ <strong data-start="2589" data-end="2618">Errors — What is failing?</strong></h1>
<p data-start="2620" data-end="2669">Errors represent <strong data-start="2637" data-end="2668">failed or degraded requests</strong>.</p>
<h3 data-start="2671" data-end="2690">Explicit Errors</h3>
<ul data-start="2691" data-end="2772">
<li data-start="2691" data-end="2708">
<p data-start="2693" data-end="2708">HTTP 4xx, 5xx</p>
</li>
<li data-start="2709" data-end="2723">
<p data-start="2711" data-end="2723">Exceptions</p>
</li>
<li data-start="2724" data-end="2745">
<p data-start="2726" data-end="2745">Failed DB queries</p>
</li>
<li data-start="2746" data-end="2772">
<p data-start="2748" data-end="2772">Message retry failures</p>
</li>
</ul>
<h3 data-start="2774" data-end="2793">Implicit Errors</h3>
<ul data-start="2794" data-end="2915">
<li data-start="2794" data-end="2831">
<p data-start="2796" data-end="2831">Requests so slow they violate SLO</p>
</li>
<li data-start="2832" data-end="2875">
<p data-start="2834" data-end="2875">Partial failures in distributed systems</p>
</li>
<li data-start="2876" data-end="2915">
<p data-start="2878" data-end="2915">Timeouts due to downstream services</p>
</li>
</ul>
<p data-start="2917" data-end="2956">Errors show <strong data-start="2929" data-end="2940">quality</strong> of the service.</p>
<hr data-start="2958" data-end="2961">
<h1 data-start="2963" data-end="3009">5️⃣ <strong data-start="2969" data-end="3009">Saturation — How full is the system?</strong></h1>
<p data-start="3011" data-end="3056">Saturation indicates <strong data-start="3032" data-end="3055">resource exhaustion</strong>.</p>
<p data-start="3058" data-end="3076">Common indicators:</p>
<ul data-start="3077" data-end="3220">
<li data-start="3077" data-end="3093">
<p data-start="3079" data-end="3093">CPU &gt; 85–90%</p>
</li>
<li data-start="3094" data-end="3118">
<p data-start="3096" data-end="3118">Memory nearing limit</p>
</li>
<li data-start="3119" data-end="3142">
<p data-start="3121" data-end="3142">Disk IOPS saturated</p>
</li>
<li data-start="3143" data-end="3170">
<p data-start="3145" data-end="3170">DB connection pool full</p>
</li>
<li data-start="3171" data-end="3197">
<p data-start="3173" data-end="3197">Thread pool exhaustion</p>
</li>
<li data-start="3198" data-end="3220">
<p data-start="3200" data-end="3220">Kafka consumer lag</p>
</li>
</ul>
<p data-start="3222" data-end="3272">Saturation predicts failure <strong data-start="3250" data-end="3260">before</strong> it happens.</p>
<hr data-start="3274" data-end="3277">
<h1 data-start="3279" data-end="3327">6️⃣ Golden Signals Architecture (Text Diagram)</h1>
<pre class="overflow-visible!" data-start="3329" data-end="4088"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>                     ┌──────────────────────────┐
                     │      Golden Signals       │
                     │  Latency                  │
Client → System →     │  Traffic                 │ → Observability → Alerts/SLOs/RCA
                     │  Errors                  │
                     │  Saturation              │
                     └──────────────────────────┘
                               ↓
                   Telemetry </span><span><span class="hljs-title function_">Collectors</span></span><span> </span><span><span class="hljs-params">(OpenTelemetry/Agents)</span></span><span>
                               ↓
                      Metrics + Logs + Traces
                               ↓
            Dashboards (Grafana / ELK / Datadog / CloudWatch / Azure)
                               ↓
                     Notifications + Auto-Remediation
</span></span></code></div></div></pre>
<p data-start="4090" data-end="4146">This is used by <strong data-start="4106" data-end="4145">every modern observability platform</strong>.</p>
<hr data-start="4148" data-end="4151">
<h1 data-start="4153" data-end="4194">7️⃣ Tool-Neutral Golden Signal Examples</h1>
<p data-start="4196" data-end="4231">These apply broadly across systems:</p>
<h3 data-start="4233" data-end="4244">Latency</h3>
<ul data-start="4245" data-end="4347">
<li data-start="4245" data-end="4264">
<p data-start="4247" data-end="4264">API p95 latency</p>
</li>
<li data-start="4265" data-end="4287">
<p data-start="4267" data-end="4287">SQL query duration</p>
</li>
<li data-start="4288" data-end="4315">
<p data-start="4290" data-end="4315">Function execution time</p>
</li>
<li data-start="4316" data-end="4347">
<p data-start="4318" data-end="4347">External API call slowdowns</p>
</li>
</ul>
<h3 data-start="4349" data-end="4360">Traffic</h3>
<ul data-start="4361" data-end="4455">
<li data-start="4361" data-end="4384">
<p data-start="4363" data-end="4384">Requests per second</p>
</li>
<li data-start="4385" data-end="4417">
<p data-start="4387" data-end="4417">Messages ingested per second</p>
</li>
<li data-start="4418" data-end="4440">
<p data-start="4420" data-end="4440">Active connections</p>
</li>
<li data-start="4441" data-end="4455">
<p data-start="4443" data-end="4455">Page views</p>
</li>
</ul>
<h3 data-start="4457" data-end="4467">Errors</h3>
<ul data-start="4468" data-end="4544">
<li data-start="4468" data-end="4480">
<p data-start="4470" data-end="4480">HTTP 5xx</p>
</li>
<li data-start="4481" data-end="4503">
<p data-start="4483" data-end="4503">Timeout exceptions</p>
</li>
<li data-start="4504" data-end="4527">
<p data-start="4506" data-end="4527">Dependency failures</p>
</li>
<li data-start="4528" data-end="4544">
<p data-start="4530" data-end="4544">Retry storms</p>
</li>
</ul>
<h3 data-start="4546" data-end="4560">Saturation</h3>
<ul data-start="4561" data-end="4642">
<li data-start="4561" data-end="4573">
<p data-start="4563" data-end="4573">CPU high</p>
</li>
<li data-start="4574" data-end="4589">
<p data-start="4576" data-end="4589">Memory leak</p>
</li>
<li data-start="4590" data-end="4613">
<p data-start="4592" data-end="4613">Disk I/O bottleneck</p>
</li>
<li data-start="4614" data-end="4642">
<p data-start="4616" data-end="4642">DB connection exhaustion</p>
</li>
</ul>
<hr data-start="4644" data-end="4647">
<h1 data-start="4649" data-end="4690">8️⃣ Hands-On Exercises (Vendor-Neutral)</h1>
<h2 data-start="4692" data-end="4726">🔧 Exercise A — Measure Latency</h2>
<p data-start="4727" data-end="4738">Prometheus:</p>
<pre class="overflow-visible!" data-start="4739" data-end="4825"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
</span></code></div></div></pre>
<p data-start="4827" data-end="4842">ELK/OpenSearch:</p>
<pre class="overflow-visible!" data-start="4843" data-end="4902"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"range"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"latency_ms"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"gte"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">500</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h2 data-start="4904" data-end="4938">🔧 Exercise B — Measure Traffic</h2>
<p data-start="4939" data-end="4950">Prometheus:</p>
<pre class="overflow-visible!" data-start="4951" data-end="4994"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>rate(http_requests_total[1m])
</span></code></div></div></pre>
<h2 data-start="4996" data-end="5029">🔧 Exercise C — Measure Errors</h2>
<pre class="overflow-visible!" data-start="5030" data-end="5088"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>rate(http_requests_total{status=~"5.."}[5m])
</span></code></div></div></pre>
<h2 data-start="5090" data-end="5127">🔧 Exercise D — Measure Saturation</h2>
<pre class="overflow-visible!" data-start="5128" data-end="5206"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
</span></code></div></div></pre>
<hr data-start="5208" data-end="5211">
<h1 data-start="5213" data-end="5271">9️⃣ Real-World Outage Example (Golden Signals in Action)</h1>
<h3 data-start="5273" data-end="5289">❌ Incident</h3>
<p data-start="5290" data-end="5331">Checkout system slow during evening peak.</p>
<h3 data-start="5333" data-end="5352">Golden Signals:</h3>
<ul data-start="5353" data-end="5520">
<li data-start="5353" data-end="5383">
<p data-start="5355" data-end="5383"><strong data-start="5355" data-end="5367">Latency:</strong> p99 = 3.5 sec</p>
</li>
<li data-start="5384" data-end="5417">
<p data-start="5386" data-end="5417"><strong data-start="5386" data-end="5398">Traffic:</strong> RPS increased ×4</p>
</li>
<li data-start="5418" data-end="5470">
<p data-start="5420" data-end="5470"><strong data-start="5420" data-end="5431">Errors:</strong> 502 and DB_TIMEOUT started appearing</p>
</li>
<li data-start="5471" data-end="5520">
<p data-start="5473" data-end="5520"><strong data-start="5473" data-end="5488">Saturation:</strong> DB CPU = 92%, threads blocked</p>
</li>
</ul>
<h3 data-start="5522" data-end="5541">🎯 Root Cause</h3>
<p data-start="5542" data-end="5630">A long-running SQL report was blocking new queries → high latency → errors → saturation.</p>
<h3 data-start="5632" data-end="5647">📈 Result</h3>
<p data-start="5648" data-end="5719">Fix applied → latency dropped → errors disappeared → saturation normal.</p>
<p data-start="5721" data-end="5759">Golden Signals made the RCA immediate.</p>
<hr data-start="5761" data-end="5764">
<h1 data-start="5766" data-end="5813">🔟 Interview Questions (Beginner → Architect)</h1>
<h2 data-start="5815" data-end="5826">Beginner</h2>
<ol data-start="5827" data-end="6009">
<li data-start="5827" data-end="5865">
<p data-start="5830" data-end="5865">What are the four Golden Signals?</p>
</li>
<li data-start="5866" data-end="5887">
<p data-start="5869" data-end="5887">What is latency?</p>
</li>
<li data-start="5888" data-end="5937">
<p data-start="5891" data-end="5937">Why is p95 more useful than average latency?</p>
</li>
<li data-start="5938" data-end="5973">
<p data-start="5941" data-end="5973">What is an example of traffic?</p>
</li>
<li data-start="5974" data-end="6009">
<p data-start="5977" data-end="6009">What does saturation indicate?</p>
</li>
</ol>
<h2 data-start="6011" data-end="6026">Intermediate</h2>
<ol data-start="6027" data-end="6255">
<li data-start="6027" data-end="6085">
<p data-start="6030" data-end="6085">Explain the relationship between traffic and latency.</p>
</li>
<li data-start="6086" data-end="6116">
<p data-start="6089" data-end="6116">What are implicit errors?</p>
</li>
<li data-start="6117" data-end="6171">
<p data-start="6120" data-end="6171">What happens when a DB connection pool saturates?</p>
</li>
<li data-start="6172" data-end="6218">
<p data-start="6175" data-end="6218">How can latency hide downstream failures?</p>
</li>
<li data-start="6219" data-end="6255">
<p data-start="6222" data-end="6255">How do you detect error spikes?</p>
</li>
</ol>
<h2 data-start="6257" data-end="6266">Senior</h2>
<ol data-start="6267" data-end="6568">
<li data-start="6267" data-end="6325">
<p data-start="6270" data-end="6325">Design a Golden Signals dashboard for a microservice.</p>
</li>
<li data-start="6326" data-end="6379">
<p data-start="6329" data-end="6379">How do you detect hidden latency (tail latency)?</p>
</li>
<li data-start="6380" data-end="6442">
<p data-start="6383" data-end="6442">Explain saturation in thread pools, DB pools, and queues.</p>
</li>
<li data-start="6443" data-end="6511">
<p data-start="6446" data-end="6511">What is a retry storm and how does it relate to Golden Signals?</p>
</li>
<li data-start="6512" data-end="6568">
<p data-start="6515" data-end="6568">How do Golden Signals shape auto-scaling decisions?</p>
</li>
</ol>
<h2 data-start="6570" data-end="6582">Architect</h2>
<ol data-start="6583" data-end="6883">
<li data-start="6583" data-end="6654">
<p data-start="6586" data-end="6654">Implement Golden Signals across 300 microservices in hybrid cloud.</p>
</li>
<li data-start="6655" data-end="6716">
<p data-start="6658" data-end="6716">How do you enforce Golden Signal standards across teams?</p>
</li>
<li data-start="6717" data-end="6782">
<p data-start="6720" data-end="6782">How do you connect Golden Signals to SLOs and business KPIs?</p>
</li>
<li data-start="6783" data-end="6827">
<p data-start="6786" data-end="6827">Explain how Golden Signals reduce MTTR.</p>
</li>
<li data-start="6828" data-end="6883">
<p data-start="6831" data-end="6883">How do you design multi-region signal aggregation?</p>
</li>
</ol>
<hr data-start="6885" data-end="6888">
<h1 data-start="6890" data-end="6918">1️⃣1️⃣ Your Learning Notes</h1>
<pre class="overflow-visible!" data-start="6920" data-end="7065"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Today</span></span><span> </span><span><span class="hljs-built_in">I</span></span><span> </span><span><span class="hljs-variable">learned</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-built_in">Which</span></span><span> </span><span><span class="hljs-variable">Golden</span></span><span> </span><span><span class="hljs-variable">Signal</span></span><span> </span><span><span class="hljs-variable">was</span></span><span> </span><span><span class="hljs-variable">easiest</span></span><span> </span><span><span class="hljs-variable">to</span></span><span> </span><span><span class="hljs-variable">understand</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-built_in">Which</span></span><span> </span><span><span class="hljs-variable">one</span></span><span> </span><span><span class="hljs-variable">was</span></span><span> </span><span><span class="hljs-variable">hardest</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-built_in">Which</span></span><span> </span><span><span class="hljs-variable">tools</span></span><span> </span><span><span class="hljs-built_in">I</span></span><span> </span><span><span class="hljs-variable">tested</span></span><span> </span><span><span class="hljs-variable">today</span></span><span><span class="hljs-operator">:</span></span><span>
</span><span><span class="hljs-variable">What</span></span><span> </span><span><span class="hljs-built_in">I</span></span><span> </span><span><span class="hljs-variable">need</span></span><span> </span><span><span class="hljs-variable">to</span></span><span> </span><span><span class="hljs-variable">review</span></span><span><span class="hljs-operator">:</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="7067" data-end="7070">
<h1 data-start="7072" data-end="7095">📢 <strong data-start="7077" data-end="7093">Next → Day 4</strong></h1>
<h3 data-start="7096" data-end="7159">SLI / SLO / SLA — <em data-start="7118" data-end="7159">The backbone of reliability engineering</em></h3>