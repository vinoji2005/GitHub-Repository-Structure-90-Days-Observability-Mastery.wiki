<h1 data-start="296" data-end="369">📘 <strong data-start="301" data-end="367">Day 4 — SLI, SLO, SLA: The Backbone of Reliability Engineering</strong></h1>
<h3 data-start="370" data-end="433"><em data-start="374" data-end="433">(GitHub Wiki Edition — Structured, Clean, Vendor-Neutral)</em></h3>
<hr data-start="435" data-end="438">
<h2 data-start="440" data-end="458">📝 <strong data-start="446" data-end="458">Overview</strong></h2>
<p data-start="460" data-end="554">SLI, SLO, and SLA are the <strong data-start="486" data-end="502">core pillars</strong> of Site Reliability Engineering (SRE). They define:</p>
<ul data-start="556" data-end="665">
<li data-start="556" data-end="585">
<p data-start="558" data-end="585"><strong data-start="558" data-end="565">SLI</strong> → What we measure</p>
</li>
<li data-start="586" data-end="621">
<p data-start="588" data-end="621"><strong data-start="588" data-end="595">SLO</strong> → What target we expect</p>
</li>
<li data-start="622" data-end="665">
<p data-start="624" data-end="665"><strong data-start="624" data-end="631">SLA</strong> → What we promise contractually</p>
</li>
</ul>
<p data-start="667" data-end="700">After today, you will be able to:</p>
<ul data-start="702" data-end="947">
<li data-start="702" data-end="728">
<p data-start="704" data-end="728">Define meaningful SLIs</p>
</li>
<li data-start="729" data-end="766">
<p data-start="731" data-end="766">Set realistic and measurable SLOs</p>
</li>
<li data-start="767" data-end="795">
<p data-start="769" data-end="795">Understand error budgets</p>
</li>
<li data-start="796" data-end="846">
<p data-start="798" data-end="846">Understand how SLOs guide deployment decisions</p>
</li>
<li data-start="847" data-end="896">
<p data-start="849" data-end="896">Connect Golden Signals → SLIs → SLOs → Alerts</p>
</li>
<li data-start="897" data-end="947">
<p data-start="899" data-end="947">Answer SRE architect–level interview questions</p>
</li>
</ul>
<hr data-start="949" data-end="952">
<h1 data-start="954" data-end="1004">1️⃣ <strong data-start="960" data-end="1004">What Are SLI, SLO, SLA? (Simple &amp; Clear)</strong></h1>
<hr data-start="1006" data-end="1009">
<h2 data-start="1011" data-end="1049">✔ <strong data-start="1016" data-end="1049">SLI — Service Level Indicator</strong></h2>
<p data-start="1050" data-end="1103"><strong data-start="1050" data-end="1103">A measurable metric that reflects service health.</strong></p>
<p data-start="1105" data-end="1114">Examples:</p>
<ul data-start="1115" data-end="1225">
<li data-start="1115" data-end="1132">
<p data-start="1117" data-end="1132">Latency (p95)</p>
</li>
<li data-start="1133" data-end="1151">
<p data-start="1135" data-end="1151">Error rate (%)</p>
</li>
<li data-start="1152" data-end="1172">
<p data-start="1154" data-end="1172">Availability (%)</p>
</li>
<li data-start="1173" data-end="1193">
<p data-start="1175" data-end="1193">Throughput (RPS)</p>
</li>
<li data-start="1194" data-end="1209">
<p data-start="1196" data-end="1209">Queue delay</p>
</li>
<li data-start="1210" data-end="1225">
<p data-start="1212" data-end="1225">Apdex Score</p>
</li>
</ul>
<p data-start="1227" data-end="1254">SLI answers the question:</p>
<blockquote data-start="1255" data-end="1323">
<p data-start="1257" data-end="1323">“What exactly should we measure to know if the system is healthy?”</p>
</blockquote>
<hr data-start="1325" data-end="1328">
<h2 data-start="1330" data-end="1368">✔ <strong data-start="1335" data-end="1368">SLO — Service Level Objective</strong></h2>
<p data-start="1369" data-end="1402"><strong data-start="1369" data-end="1389">A target or goal</strong> for the SLI.</p>
<p data-start="1404" data-end="1413">Examples:</p>
<ul data-start="1414" data-end="1519">
<li data-start="1414" data-end="1450">
<p data-start="1416" data-end="1450">95% of API requests under 300 ms</p>
</li>
<li data-start="1451" data-end="1470">
<p data-start="1453" data-end="1470">Error rate &lt; 1%</p>
</li>
<li data-start="1471" data-end="1495">
<p data-start="1473" data-end="1495">Availability ≥ 99.9%</p>
</li>
<li data-start="1496" data-end="1519">
<p data-start="1498" data-end="1519">Queue delay &lt; 2 sec</p>
</li>
</ul>
<p data-start="1521" data-end="1548">SLO answers the question:</p>
<blockquote data-start="1549" data-end="1604">
<p data-start="1551" data-end="1604">“What is the performance target we want to maintain?”</p>
</blockquote>
<hr data-start="1606" data-end="1609">
<h2 data-start="1611" data-end="1649">✔ <strong data-start="1616" data-end="1649">SLA — Service Level Agreement</strong></h2>
<p data-start="1650" data-end="1728">A <strong data-start="1652" data-end="1673">business contract</strong> with penalties if reliability drops below a threshold.</p>
<p data-start="1730" data-end="1739">Examples:</p>
<ul data-start="1740" data-end="1846">
<li data-start="1740" data-end="1799">
<p data-start="1742" data-end="1799">If availability &lt; 99.9%, the customer receives a credit</p>
</li>
<li data-start="1800" data-end="1846">
<p data-start="1802" data-end="1846">If API is down &gt; 40 minutes/month → refund</p>
</li>
</ul>
<p data-start="1848" data-end="1919">SLA is <strong data-start="1855" data-end="1864">legal</strong>.<br data-start="1865" data-end="1868">
SLO is <strong data-start="1875" data-end="1892">internal goal</strong>.<br data-start="1893" data-end="1896">
SLI is <strong data-start="1903" data-end="1918">measurement</strong>.</p>
<hr data-start="1921" data-end="1924">
<h1 data-start="1926" data-end="1970">2️⃣ <strong data-start="1932" data-end="1970">How SLIs Connect to Golden Signals</strong></h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Golden Signal | Example SLI
-- | --
Latency | p95 < 300 ms
Traffic | RPS handled without degradation
Errors | Error rate < 1%
Saturation | CPU usage < 85%

</div></div>
<p data-start="2172" data-end="2236"><strong data-start="2172" data-end="2236">Golden Signals → measurable SLIs → form SLOs → drive alerts.</strong></p>
<hr data-start="2238" data-end="2241">
<h1 data-start="2243" data-end="2298">3️⃣ <strong data-start="2249" data-end="2298">Error Budget — The MOST Important SRE Concept</strong></h1>
<p data-start="2300" data-end="2363">An error budget is the <strong data-start="2323" data-end="2349">allowed failure window</strong> based on SLO.</p>
<p data-start="2365" data-end="2377">Example SLO:</p>
<pre class="overflow-visible!" data-start="2378" data-end="2409"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">Availability SLO:</span></span><span> </span><span><span class="hljs-number">99.9</span></span><span><span class="hljs-string">%</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2411" data-end="2424">Error budget:</p>
<pre class="overflow-visible!" data-start="2425" data-end="2472"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Allowed downtime </span><span><span class="hljs-keyword">per</span></span><span> </span><span><span class="hljs-keyword">month</span></span><span> ≈ </span><span><span class="hljs-number">43</span></span><span> minutes
</span></span></code></div></div></pre>
<h3 data-start="2474" data-end="2510">⚠️ If error budget is exhausted:</h3>
<ul data-start="2511" data-end="2603">
<li data-start="2511" data-end="2533">
<p data-start="2513" data-end="2533">Freeze deployments</p>
</li>
<li data-start="2534" data-end="2572">
<p data-start="2536" data-end="2572">Engineering focuses on reliability</p>
</li>
<li data-start="2573" data-end="2603">
<p data-start="2575" data-end="2603">Architecture must be fixed</p>
</li>
</ul>
<h3 data-start="2605" data-end="2638">⚡ If error budget is healthy:</h3>
<ul data-start="2639" data-end="2690">
<li data-start="2639" data-end="2661">
<p data-start="2641" data-end="2661">Faster deployments</p>
</li>
<li data-start="2662" data-end="2690">
<p data-start="2664" data-end="2690">More experiments allowed</p>
</li>
</ul>
<p data-start="2692" data-end="2758">Error budget lets SRE control <strong data-start="2722" data-end="2757">feature velocity vs reliability</strong>.</p>
<hr data-start="2760" data-end="2763">
<h1 data-start="2765" data-end="2814">4️⃣ <strong data-start="2771" data-end="2814">Examples of Real SLOs Across Industries</strong></h1>
<h3 data-start="2816" data-end="2835"><strong data-start="2820" data-end="2835">API Service</strong></h3>
<ul data-start="2836" data-end="2907">
<li data-start="2836" data-end="2856">
<p data-start="2838" data-end="2856">SLI: p95 latency</p>
</li>
<li data-start="2857" data-end="2873">
<p data-start="2859" data-end="2873">SLO: &lt; 300ms</p>
</li>
<li data-start="2874" data-end="2893">
<p data-start="2876" data-end="2893">SLI: Error rate</p>
</li>
<li data-start="2894" data-end="2907">
<p data-start="2896" data-end="2907">SLO: &lt; 1%</p>
</li>
</ul>
<h3 data-start="2909" data-end="2927"><strong data-start="2913" data-end="2927">Mobile App</strong></h3>
<ul data-start="2928" data-end="2973">
<li data-start="2928" data-end="2956">
<p data-start="2930" data-end="2956">SLI: Crash-free sessions</p>
</li>
<li data-start="2957" data-end="2973">
<p data-start="2959" data-end="2973">SLO: &gt; 99.5%</p>
</li>
</ul>
<h3 data-start="2975" data-end="3027"><strong data-start="2979" data-end="3027">Function Apps (AWS Lambda / Azure Functions)</strong></h3>
<ul data-start="3028" data-end="3089">
<li data-start="3028" data-end="3052">
<p data-start="3030" data-end="3052">SLI: Cold start time</p>
</li>
<li data-start="3053" data-end="3089">
<p data-start="3055" data-end="3089">SLO: &lt; 800ms for 95% of requests</p>
</li>
</ul>
<h3 data-start="3091" data-end="3107"><strong data-start="3095" data-end="3107">Database</strong></h3>
<ul data-start="3108" data-end="3153">
<li data-start="3108" data-end="3135">
<p data-start="3110" data-end="3135">SLI: Query success rate</p>
</li>
<li data-start="3136" data-end="3153">
<p data-start="3138" data-end="3153">SLO: &gt; 99.99%</p>
</li>
</ul>
<h3 data-start="3155" data-end="3182"><strong data-start="3159" data-end="3182">E-commerce Checkout</strong></h3>
<ul data-start="3183" data-end="3237">
<li data-start="3183" data-end="3220">
<p data-start="3185" data-end="3220">SLI: Steps completed successfully</p>
</li>
<li data-start="3221" data-end="3237">
<p data-start="3223" data-end="3237">SLO: &gt; 99.8%</p>
</li>
</ul>
<hr data-start="3239" data-end="3242">
<h1 data-start="3244" data-end="3288">5️⃣ <strong data-start="3250" data-end="3288">How to Build an SLO (Step-by-Step)</strong></h1>
<hr data-start="3290" data-end="3293">
<h2 data-start="3295" data-end="3336"><strong data-start="3298" data-end="3336">Step 1 — Identify the user journey</strong></h2>
<p data-start="3337" data-end="3345">Example:</p>
<ul data-start="3346" data-end="3384">
<li data-start="3346" data-end="3355">
<p data-start="3348" data-end="3355">Login</p>
</li>
<li data-start="3356" data-end="3371">
<p data-start="3358" data-end="3371">Add to Cart</p>
</li>
<li data-start="3372" data-end="3384">
<p data-start="3374" data-end="3384">Checkout</p>
</li>
</ul>
<h2 data-start="3386" data-end="3413"><strong data-start="3389" data-end="3413">Step 2 — Choose SLIs</strong></h2>
<p data-start="3414" data-end="3423">Examples:</p>
<ul data-start="3424" data-end="3467">
<li data-start="3424" data-end="3435">
<p data-start="3426" data-end="3435">Latency</p>
</li>
<li data-start="3436" data-end="3452">
<p data-start="3438" data-end="3452">Availability</p>
</li>
<li data-start="3453" data-end="3467">
<p data-start="3455" data-end="3467">Error rate</p>
</li>
</ul>
<h2 data-start="3469" data-end="3500"><strong data-start="3472" data-end="3500">Step 3 — Set SLO Targets</strong></h2>
<p data-start="3501" data-end="3510">Examples:</p>
<ul data-start="3511" data-end="3555">
<li data-start="3511" data-end="3531">
<p data-start="3513" data-end="3531">99% availability</p>
</li>
<li data-start="3532" data-end="3555">
<p data-start="3534" data-end="3555">p95 &lt; 200ms latency</p>
</li>
</ul>
<h2 data-start="3557" data-end="3595"><strong data-start="3560" data-end="3595">Step 4 — Calculate Error Budget</strong></h2>
<p data-start="3596" data-end="3604">Example:</p>
<pre class="overflow-visible!" data-start="3605" data-end="3659"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-number">99</span></span><span><span class="hljs-operator">%</span></span><span> SLO </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">7.2</span></span><span> hours downtime allowed </span><span><span class="hljs-keyword">per</span></span><span> </span><span><span class="hljs-keyword">month</span></span><span>
</span></span></code></div></div></pre>
<h2 data-start="3661" data-end="3697"><strong data-start="3664" data-end="3697">Step 5 — Monitor continuously</strong></h2>
<ul data-start="3698" data-end="3751">
<li data-start="3698" data-end="3712">
<p data-start="3700" data-end="3712">Dashboards</p>
</li>
<li data-start="3713" data-end="3723">
<p data-start="3715" data-end="3723">Alerts</p>
</li>
<li data-start="3724" data-end="3751">
<p data-start="3726" data-end="3751">Logs + metrics + traces</p>
</li>
</ul>
<h2 data-start="3753" data-end="3795"><strong data-start="3756" data-end="3795">Step 6 — Use SLOs to guide releases</strong></h2>
<p data-start="3796" data-end="3842">SRE teams pause deployments when SLOs degrade.</p>
<hr data-start="3844" data-end="3847">
<h1 data-start="3849" data-end="3901">6️⃣ <strong data-start="3855" data-end="3901">Vendor-Neutral Examples of SLI Measurement</strong></h1>
<hr data-start="3903" data-end="3906">
<h2 data-start="3908" data-end="3943"><strong data-start="3911" data-end="3943">Prometheus (PromQL) Examples</strong></h2>
<p data-start="3945" data-end="3963"><strong data-start="3945" data-end="3963">Latency (p95):</strong></p>
<pre class="overflow-visible!" data-start="3964" data-end="4050"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
</span></code></div></div></pre>
<p data-start="4052" data-end="4067"><strong data-start="4052" data-end="4067">Error rate:</strong></p>
<pre class="overflow-visible!" data-start="4068" data-end="4126"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-promql"><span>rate(http_requests_total{status=~"5.."}[5m])
</span></code></div></div></pre>
<hr data-start="4128" data-end="4131">
<h2 data-start="4133" data-end="4164"><strong data-start="4136" data-end="4164">ELK / OpenSearch Example</strong></h2>
<pre class="overflow-visible!" data-start="4165" data-end="4224"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"range"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"latency_ms"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"gte"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">300</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4226" data-end="4229">
<h2 data-start="4231" data-end="4272"><strong data-start="4234" data-end="4272">OpenTelemetry Semantic Conventions</strong></h2>
<pre class="overflow-visible!" data-start="4273" data-end="4349"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http.</span><span><span class="hljs-keyword">server</span></span><span>.duration
http.client.duration
db.</span><span><span class="hljs-keyword">system</span></span><span>
messaging.</span><span><span class="hljs-keyword">system</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4351" data-end="4354">
<h2 data-start="4356" data-end="4377"><strong data-start="4359" data-end="4377">AWS CloudWatch</strong></h2>
<ul data-start="4378" data-end="4450">
<li data-start="4378" data-end="4398">
<p data-start="4380" data-end="4398">API availability</p>
</li>
<li data-start="4399" data-end="4419">
<p data-start="4401" data-end="4419">Error 5xx counts</p>
</li>
<li data-start="4420" data-end="4450">
<p data-start="4422" data-end="4450">Latency percentile metrics</p>
</li>
</ul>
<hr data-start="4452" data-end="4455">
<h2 data-start="4457" data-end="4488"><strong data-start="4460" data-end="4488">Azure Monitor (optional)</strong></h2>
<pre class="overflow-visible!" data-start="4489" data-end="4544"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-kql"><span>requests
| summarize percentile(duration,95)
</span></code></div></div></pre>
<hr data-start="4546" data-end="4549">
<h1 data-start="4551" data-end="4593">7️⃣ <strong data-start="4557" data-end="4593">SLO Dashboards (What to Include)</strong></h1>
<h3 data-start="4595" data-end="4608">✔ Latency</h3>
<ul data-start="4609" data-end="4643">
<li data-start="4609" data-end="4626">
<p data-start="4611" data-end="4626">p50, p95, p99</p>
</li>
<li data-start="4627" data-end="4643">
<p data-start="4629" data-end="4643">Per endpoint</p>
</li>
</ul>
<h3 data-start="4645" data-end="4657">✔ Errors</h3>
<ul data-start="4658" data-end="4699">
<li data-start="4658" data-end="4672">
<p data-start="4660" data-end="4672">4xx vs 5xx</p>
</li>
<li data-start="4673" data-end="4699">
<p data-start="4675" data-end="4699">Error budget burn rate</p>
</li>
</ul>
<h3 data-start="4701" data-end="4719">✔ Availability</h3>
<ul data-start="4720" data-end="4756">
<li data-start="4720" data-end="4732">
<p data-start="4722" data-end="4732">Uptime %</p>
</li>
<li data-start="4733" data-end="4756">
<p data-start="4735" data-end="4756">Region-level health</p>
</li>
</ul>
<h3 data-start="4758" data-end="4774">✔ Saturation</h3>
<ul data-start="4775" data-end="4806">
<li data-start="4775" data-end="4806">
<p data-start="4777" data-end="4806">CPU, memory, I/O thresholds</p>
</li>
</ul>
<h3 data-start="4808" data-end="4830">✔ Burn Rate Alerts</h3>
<ul data-start="4831" data-end="4881">
<li data-start="4831" data-end="4854">
<p data-start="4833" data-end="4854">Fast burn (minutes)</p>
</li>
<li data-start="4855" data-end="4881">
<p data-start="4857" data-end="4881">Slow burn (hours/days)</p>
</li>
</ul>
<hr data-start="4883" data-end="4886">
<h1 data-start="4888" data-end="4952">8️⃣ <strong data-start="4894" data-end="4952">Real-World Example — Using SLOs to Solve a Major Issue</strong></h1>
<h3 data-start="4954" data-end="4967">Incident:</h3>
<p data-start="4968" data-end="5008">Checkout API latency increases suddenly.</p>
<h3 data-start="5010" data-end="5028">SLIs detected:</h3>
<ul data-start="5029" data-end="5115">
<li data-start="5029" data-end="5058">
<p data-start="5031" data-end="5058">p95 latency → 2.8 seconds</p>
</li>
<li data-start="5059" data-end="5078">
<p data-start="5061" data-end="5078">Error rate → 3%</p>
</li>
<li data-start="5079" data-end="5115">
<p data-start="5081" data-end="5115">Availability → 98.4% (below SLO)</p>
</li>
</ul>
<h3 data-start="5117" data-end="5134">Error budget:</h3>
<p data-start="5135" data-end="5157">Consumed 60% in 1 day.</p>
<h3 data-start="5159" data-end="5174">SRE Action:</h3>
<ul data-start="5175" data-end="5272">
<li data-start="5175" data-end="5197">
<p data-start="5177" data-end="5197">Freeze deployments</p>
</li>
<li data-start="5198" data-end="5215">
<p data-start="5200" data-end="5215">Added caching</p>
</li>
<li data-start="5216" data-end="5246">
<p data-start="5218" data-end="5246">Increased DB read replicas</p>
</li>
<li data-start="5247" data-end="5272">
<p data-start="5249" data-end="5272">Tuned connection pool</p>
</li>
</ul>
<h3 data-start="5274" data-end="5285">Result:</h3>
<p data-start="5286" data-end="5314">SLO restored within 2 hours.</p>
<hr data-start="5316" data-end="5319">
<h1 data-start="5321" data-end="5352">9️⃣ <strong data-start="5327" data-end="5352">Hands-On Labs — Day 4</strong></h1>
<hr data-start="5354" data-end="5357">
<h3 data-start="5359" data-end="5399">🔧 <strong data-start="5366" data-end="5399">Lab 1 — Create Your First SLI</strong></h3>
<p data-start="5400" data-end="5426">Pick a service and define:</p>
<ul data-start="5427" data-end="5482">
<li data-start="5427" data-end="5442">
<p data-start="5429" data-end="5442">Latency SLI</p>
</li>
<li data-start="5443" data-end="5461">
<p data-start="5445" data-end="5461">Error rate SLI</p>
</li>
<li data-start="5462" data-end="5482">
<p data-start="5464" data-end="5482">Availability SLI</p>
</li>
</ul>
<h3 data-start="5484" data-end="5516">🔧 <strong data-start="5491" data-end="5516">Lab 2 — Define an SLO</strong></h3>
<p data-start="5517" data-end="5525">Example:</p>
<pre class="overflow-visible!" data-start="5526" data-end="5565"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-number">99.5</span></span><span><span class="hljs-operator">%</span></span><span> availability </span><span><span class="hljs-keyword">over</span></span><span> </span><span><span class="hljs-number">30</span></span><span> days
</span></span></code></div></div></pre>
<h3 data-start="5567" data-end="5608">🔧 <strong data-start="5574" data-end="5608">Lab 3 — Calculate Error Budget</strong></h3>
<p data-start="5609" data-end="5617">Example:</p>
<pre class="overflow-visible!" data-start="5618" data-end="5667"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-number">99.5</span></span><span><span class="hljs-operator">%</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">3</span></span><span>h </span><span><span class="hljs-number">36</span></span><span>m downtime allowed </span><span><span class="hljs-keyword">per</span></span><span> </span><span><span class="hljs-keyword">month</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="5669" data-end="5717">🔧 <strong data-start="5676" data-end="5717">Lab 4 — Build an SLO Panel in Grafana</strong></h3>
<p data-start="5718" data-end="5732">Panels to add:</p>
<ul data-start="5733" data-end="5807">
<li data-start="5733" data-end="5752">
<p data-start="5735" data-end="5752">ApiLatency(p95)</p>
</li>
<li data-start="5753" data-end="5766">
<p data-start="5755" data-end="5766">ErrorRate</p>
</li>
<li data-start="5767" data-end="5793">
<p data-start="5769" data-end="5793">Availability run chart</p>
</li>
<li data-start="5794" data-end="5807">
<p data-start="5796" data-end="5807">Burn rate</p>
</li>
</ul>
<hr data-start="5809" data-end="5812">
<h1 data-start="5814" data-end="5850">🔟 <strong data-start="5819" data-end="5850">Interview Questions — Day 4</strong></h1>
<hr data-start="5852" data-end="5855">
<h2 data-start="5857" data-end="5868">Beginner</h2>
<ol data-start="5869" data-end="5931">
<li data-start="5869" data-end="5889">
<p data-start="5872" data-end="5889">What is an SLI?</p>
</li>
<li data-start="5890" data-end="5910">
<p data-start="5893" data-end="5910">What is an SLO?</p>
</li>
<li data-start="5911" data-end="5931">
<p data-start="5914" data-end="5931">What is an SLA?</p>
</li>
</ol>
<hr data-start="5933" data-end="5936">
<h2 data-start="5938" data-end="5953">Intermediate</h2>
<ol data-start="5954" data-end="6079">
<li data-start="5954" data-end="6003">
<p data-start="5957" data-end="6003">Why is p95 more useful than average latency?</p>
</li>
<li data-start="6004" data-end="6033">
<p data-start="6007" data-end="6033">What is an error budget?</p>
</li>
<li data-start="6034" data-end="6079">
<p data-start="6037" data-end="6079">How does SRE use SLOs to reduce outages?</p>
</li>
</ol>
<hr data-start="6081" data-end="6084">
<h2 data-start="6086" data-end="6095">Senior</h2>
<ol data-start="6096" data-end="6242">
<li data-start="6096" data-end="6143">
<p data-start="6099" data-end="6143">Design SLOs for a microservices-based API.</p>
</li>
<li data-start="6144" data-end="6193">
<p data-start="6147" data-end="6193">How do you calculate error-budget burn rate?</p>
</li>
<li data-start="6194" data-end="6242">
<p data-start="6197" data-end="6242">How do SLOs influence deployment decisions?</p>
</li>
</ol>
<hr data-start="6244" data-end="6247">
<h2 data-start="6249" data-end="6261">Architect</h2>
<ol data-start="6262" data-end="6419">
<li data-start="6262" data-end="6312">
<p data-start="6265" data-end="6312">Build an SLO strategy for 500+ microservices.</p>
</li>
<li data-start="6313" data-end="6359">
<p data-start="6316" data-end="6359">How do you align SLOs with business KPIs?</p>
</li>
<li data-start="6360" data-end="6419">
<p data-start="6363" data-end="6419">How do you enforce SLO adoption across multiple teams?</p>
</li>
</ol>
<hr data-start="6421" data-end="6424">
<h1 data-start="6426" data-end="6454">📝 <strong data-start="6431" data-end="6454">Your Learning Notes</strong></h1>
<pre class="overflow-visible!" data-start="6456" data-end="6595"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">What I understood clearly:</span></span><span>
</span><span><span class="hljs-attr">Which SLI is most important for my workload:</span></span><span>
</span><span><span class="hljs-attr">How I will define SLOs for my system:</span></span><span>
</span><span><span class="hljs-attr">Questions to revisit:</span></span><span>
</span></span></code></div></div></pre>
