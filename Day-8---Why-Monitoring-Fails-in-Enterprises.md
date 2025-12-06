<h1 data-start="303" data-end="354">📘 <strong data-start="308" data-end="352">Day 8 — Service Maps &amp; Dependency Graphs</strong></h1>
<h3 data-start="355" data-end="426"><em data-start="359" data-end="426">Understanding Your System Like an Architect (GitHub Wiki Edition)</em></h3>
<hr data-start="428" data-end="431">
<h2 data-start="433" data-end="461">🎯 <strong data-start="439" data-end="461">Learning Objective</strong></h2>
<p data-start="463" data-end="504">By the end of Day 8, you will understand:</p>
<ul data-start="506" data-end="817">
<li data-start="506" data-end="531">
<p data-start="508" data-end="531">What service maps are</p>
</li>
<li data-start="532" data-end="562">
<p data-start="534" data-end="562">How dependency graphs work</p>
</li>
<li data-start="563" data-end="630">
<p data-start="565" data-end="630">How observability platforms auto-discover service relationships</p>
</li>
<li data-start="631" data-end="680">
<p data-start="633" data-end="680">How to interpret upstream/downstream failures</p>
</li>
<li data-start="681" data-end="716">
<p data-start="683" data-end="716">How service maps accelerate RCA</p>
</li>
<li data-start="717" data-end="759">
<p data-start="719" data-end="759">How trace-based topology mapping works</p>
</li>
<li data-start="760" data-end="817">
<p data-start="762" data-end="817">How architects visualize real-time microservice flows</p>
</li>
</ul>
<p data-start="819" data-end="916">This chapter builds directly on Day 7’s Event Correlation and Day 6’s OpenTelemetry fundamentals.</p>
<hr data-start="918" data-end="921">
<h1 data-start="923" data-end="955">1️⃣ <strong data-start="929" data-end="955">What Are Service Maps?</strong></h1>
<p data-start="957" data-end="1091">Service Maps are <strong data-start="974" data-end="1025">real-time, auto-generated architecture diagrams</strong> created from telemetry signals such as traces, metrics, and logs.</p>
<p data-start="1093" data-end="1103">They show:</p>
<ul data-start="1105" data-end="1317">
<li data-start="1105" data-end="1143">
<p data-start="1107" data-end="1143">All services involved in a request</p>
</li>
<li data-start="1144" data-end="1182">
<p data-start="1146" data-end="1182">The sequence of calls between them</p>
</li>
<li data-start="1183" data-end="1229">
<p data-start="1185" data-end="1229">Dependency direction (upstream/downstream)</p>
</li>
<li data-start="1230" data-end="1265">
<p data-start="1232" data-end="1265">Traffic volume between services</p>
</li>
<li data-start="1266" data-end="1285">
<p data-start="1268" data-end="1285">Latency per hop</p>
</li>
<li data-start="1286" data-end="1301">
<p data-start="1288" data-end="1301">Error flows</p>
</li>
<li data-start="1302" data-end="1317">
<p data-start="1304" data-end="1317">Bottlenecks</p>
</li>
</ul>
<p data-start="1319" data-end="1403">Unlike static diagrams, service maps update <strong data-start="1363" data-end="1379">continuously</strong> as your system evolves.</p>
<h3 data-start="1405" data-end="1430">Example (Simplified):</h3>
<pre class="overflow-visible!" data-start="1431" data-end="1545"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">User</span></span><span> → Web App → API Gateway → Payment Service → </span><span><span class="hljs-keyword">Database</span></span><span>
                              ↘ Shipping Service
</span></span></code></div></div></pre>
<hr data-start="1547" data-end="1550">
<h1 data-start="1552" data-end="1589">2️⃣ <strong data-start="1558" data-end="1589">What Are Dependency Graphs?</strong></h1>
<p data-start="1591" data-end="1655">A dependency graph is a <strong data-start="1615" data-end="1646">distributed system topology</strong> showing:</p>
<ul data-start="1657" data-end="1832">
<li data-start="1657" data-end="1691">
<p data-start="1659" data-end="1691">Which service depends on which</p>
</li>
<li data-start="1692" data-end="1734">
<p data-start="1694" data-end="1734">What happens when dependencies degrade</p>
</li>
<li data-start="1735" data-end="1761">
<p data-start="1737" data-end="1761">How failures propagate</p>
</li>
<li data-start="1762" data-end="1802">
<p data-start="1764" data-end="1802">Critical and non-critical components</p>
</li>
<li data-start="1803" data-end="1832">
<p data-start="1805" data-end="1832">Hotspots and choke points</p>
</li>
</ul>
<h3 data-start="1834" data-end="1866">Example (Trace-Based Graph):</h3>
<pre class="overflow-visible!" data-start="1867" data-end="2056"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-code">           ┌──────────────┐
Frontend → │  API Service │ → Auth → DB
           └──────────────┘         ↑
                  │                 |
                  └── Cart Service ─┘
</span></span></span></code></div></div></pre>
<p data-start="2058" data-end="2148">These graphs help SREs and architects understand how every component fits into the system.</p>
<hr data-start="2150" data-end="2153">
<h1 data-start="2155" data-end="2188">3️⃣ <strong data-start="2161" data-end="2188">Why Service Maps Matter</strong></h1>
<p data-start="2190" data-end="2235">Service Maps solve several critical problems:</p>
<h3 data-start="2237" data-end="2275">✔ Faster RCA (Root Cause Analysis)</h3>
<p data-start="2276" data-end="2302">You can visually identify:</p>
<ul data-start="2303" data-end="2384">
<li data-start="2303" data-end="2328">
<p data-start="2305" data-end="2328">Which node is failing</p>
</li>
<li data-start="2329" data-end="2357">
<p data-start="2331" data-end="2357">Which dependency is slow</p>
</li>
<li data-start="2358" data-end="2384">
<p data-start="2360" data-end="2384">Where errors originate</p>
</li>
</ul>
<h3 data-start="2386" data-end="2418">✔ Blast Radius Understanding</h3>
<p data-start="2419" data-end="2434">Know instantly:</p>
<ul data-start="2435" data-end="2536">
<li data-start="2435" data-end="2489">
<p data-start="2437" data-end="2489">What services will break if a dependency goes down</p>
</li>
<li data-start="2490" data-end="2536">
<p data-start="2492" data-end="2536">Which downstream services require rollback</p>
</li>
</ul>
<h3 data-start="2538" data-end="2563">✔ Reduced Alert Noise</h3>
<p data-start="2564" data-end="2646">Instead of alerts firing for 20 services, the map surfaces the <strong data-start="2627" data-end="2645">one root cause</strong>.</p>
<h3 data-start="2648" data-end="2685">✔ Real-Time Architecture Insights</h3>
<p data-start="2686" data-end="2755">No more outdated PDF diagrams — maps reflect actual runtime behavior.</p>
<h3 data-start="2757" data-end="2782">✔ Helps in SLO design</h3>
<p data-start="2783" data-end="2846">Maps show <strong data-start="2793" data-end="2811">critical paths</strong> where reliability must be highest.</p>
<hr data-start="2848" data-end="2851">
<h1 data-start="2853" data-end="2906">4️⃣ <strong data-start="2859" data-end="2906">How Service Maps Are Built (Vendor-Neutral)</strong></h1>
<p data-start="2908" data-end="2940">Service maps are generated from:</p>
<ul data-start="2942" data-end="3144">
<li data-start="2942" data-end="2984">
<p data-start="2944" data-end="2984"><strong data-start="2944" data-end="2957">Trace IDs</strong> + <strong data-start="2960" data-end="2982">Span relationships</strong></p>
</li>
<li data-start="2985" data-end="3010">
<p data-start="2987" data-end="3010"><strong data-start="2987" data-end="3008">Network telemetry</strong></p>
</li>
<li data-start="3011" data-end="3037">
<p data-start="3013" data-end="3037"><strong data-start="3013" data-end="3035">Load balancer logs</strong></p>
</li>
<li data-start="3038" data-end="3083">
<p data-start="3040" data-end="3083"><strong data-start="3040" data-end="3064">Service mesh metrics</strong> (Istio, Linkerd)</p>
</li>
<li data-start="3084" data-end="3125">
<p data-start="3086" data-end="3125"><strong data-start="3086" data-end="3123">OpenTelemetry context propagation</strong></p>
</li>
<li data-start="3126" data-end="3144">
<p data-start="3128" data-end="3144"><strong data-start="3128" data-end="3142">APM agents</strong></p>
</li>
</ul>
<h3 data-start="3146" data-end="3180">Trace-based mapping (example):</h3>
<pre class="overflow-visible!" data-start="3181" data-end="3252"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-tag">Span</span></span><span> </span><span><span class="hljs-selector-tag">A</span></span><span> → </span><span><span class="hljs-selector-tag">Span</span></span><span> </span><span><span class="hljs-selector-tag">B</span></span><span> → </span><span><span class="hljs-selector-tag">Span</span></span><span> C → </span><span><span class="hljs-selector-tag">Span</span></span><span> D
Frontend → API → Payment → DB
</span></span></code></div></div></pre>
<p data-start="3254" data-end="3326">The tracing backend converts this into a dependency graph automatically.</p>
<hr data-start="3328" data-end="3331">
<h1 data-start="3333" data-end="3374">5️⃣ <strong data-start="3339" data-end="3374">Key Components of a Service Map</strong></h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Meaning
-- | --
Nodes | Microservices, functions, databases, queues
Edges | Network/API calls between nodes
Metrics on edges | Latency, error %, RPS
Metrics on nodes | CPU, memory, saturation, throughput
Color coding | Green (OK), Yellow (Warning), Red (Critical)
Topology groups | Regions, clusters, namespaces

</div></div>
<p data-start="5273" data-end="5323">Vendor changes, but the concept remains identical.</p>
<hr data-start="5325" data-end="5328">
<h1 data-start="5330" data-end="5379">9️⃣ <strong data-start="5336" data-end="5379">Service Map Architecture (Text Diagram)</strong></h1>
<pre class="overflow-visible!" data-start="5381" data-end="5685"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>    ┌──────────────┐
    │   </span><span><span class="hljs-title class_">Traces</span></span><span>      │
    │ </span><span><span class="hljs-title class_">Logs</span></span><span> + </span><span><span class="hljs-title class_">Metrics</span></span><span>│
    └───────┬──────┘
            ↓
    ┌────────────────┐
    │</span><span><span class="hljs-title class_">Topology</span></span><span> </span><span><span class="hljs-title class_">Engine</span></span><span> │ ← (</span><span><span class="hljs-title class_">OTel</span></span><span> / </span><span><span class="hljs-variable constant_">APM</span></span><span>)
    └───────┬────────┘
            ↓
    ┌──────────────────────────┐
    │</span><span><span class="hljs-title class_">Service</span></span><span> </span><span><span class="hljs-title class_">Map</span></span><span> </span><span><span class="hljs-title class_">Visualization</span></span><span> │
    └──────────────────────────┘
</span></span></code></div></div></pre>
<hr data-start="5687" data-end="5690">
<h1 data-start="5692" data-end="5722">🔟 <strong data-start="5697" data-end="5722">Hands-On Labs (Day 8)</strong></h1>
<hr data-start="5724" data-end="5727">
<h2 data-start="5729" data-end="5794">🔧 Lab 1 — Generate a Service Map using OpenTelemetry + Jaeger</h2>
<ol data-start="5796" data-end="5995">
<li data-start="5796" data-end="5852">
<p data-start="5799" data-end="5852">Deploy two microservices: <code data-start="5825" data-end="5836">service-a</code> → <code data-start="5839" data-end="5850">service-b</code></p>
</li>
<li data-start="5853" data-end="5890">
<p data-start="5856" data-end="5890">Enable OTel auto instrumentation</p>
</li>
<li data-start="5891" data-end="5914">
<p data-start="5894" data-end="5914">Run Jaeger locally</p>
</li>
<li data-start="5915" data-end="5935">
<p data-start="5918" data-end="5935">Trigger traffic</p>
</li>
<li data-start="5936" data-end="5995">
<p data-start="5939" data-end="5995">Open <strong data-start="5944" data-end="5995">Jaeger UI → System Architecture → Service Graph</strong></p>
</li>
</ol>
<hr data-start="5997" data-end="6000">
<h2 data-start="6002" data-end="6054">🔧 Lab 2 — Azure Application Map (If using Azure)</h2>
<ol data-start="6056" data-end="6204">
<li data-start="6056" data-end="6088">
<p data-start="6059" data-end="6088">Enable Application Insights</p>
</li>
<li data-start="6089" data-end="6120">
<p data-start="6092" data-end="6120">Enable Distributed Tracing</p>
</li>
<li data-start="6121" data-end="6150">
<p data-start="6124" data-end="6150">Open <strong data-start="6129" data-end="6148">Application Map</strong></p>
</li>
<li data-start="6151" data-end="6204">
<p data-start="6154" data-end="6204">Explore latency, errors, and relationship arrows</p>
</li>
</ol>
<hr data-start="6206" data-end="6209">
<h2 data-start="6211" data-end="6255">🔧 Lab 3 — AWS CloudWatch ServiceLens Map</h2>
<ol data-start="6257" data-end="6347">
<li data-start="6257" data-end="6278">
<p data-start="6260" data-end="6278">Enable AWS X-Ray</p>
</li>
<li data-start="6279" data-end="6298">
<p data-start="6282" data-end="6298">Call your APIs</p>
</li>
<li data-start="6299" data-end="6347">
<p data-start="6302" data-end="6347">Open CloudWatch → ServiceLens → Service Map</p>
</li>
</ol>
<hr data-start="6349" data-end="6352">
<h1 data-start="6354" data-end="6394">1️⃣1️⃣ <strong data-start="6363" data-end="6394">Interview Questions (Day 8)</strong></h1>
<hr data-start="6396" data-end="6399">
<h2 data-start="6401" data-end="6415">🎯 Beginner</h2>
<ul data-start="6416" data-end="6541">
<li data-start="6416" data-end="6442">
<p data-start="6418" data-end="6442">What is a service map?</p>
</li>
<li data-start="6443" data-end="6474">
<p data-start="6445" data-end="6474">What is a dependency graph?</p>
</li>
<li data-start="6475" data-end="6507">
<p data-start="6477" data-end="6507">What is an upstream service?</p>
</li>
<li data-start="6508" data-end="6541">
<p data-start="6510" data-end="6541">What is a downstream service?</p>
</li>
</ul>
<hr data-start="6543" data-end="6546">
<h2 data-start="6548" data-end="6566">🎯 Intermediate</h2>
<ul data-start="6567" data-end="6720">
<li data-start="6567" data-end="6610">
<p data-start="6569" data-end="6610">Why are service maps important for RCA?</p>
</li>
<li data-start="6611" data-end="6669">
<p data-start="6613" data-end="6669">What telemetry signals are used to build service maps?</p>
</li>
<li data-start="6670" data-end="6720">
<p data-start="6672" data-end="6720">How do service maps help identify bottlenecks?</p>
</li>
</ul>
<hr data-start="6722" data-end="6725">
<h2 data-start="6727" data-end="6739">🎯 Senior</h2>
<ul data-start="6740" data-end="6899">
<li data-start="6740" data-end="6801">
<p data-start="6742" data-end="6801">How do you detect circular dependencies in large systems?</p>
</li>
<li data-start="6802" data-end="6855">
<p data-start="6804" data-end="6855">How do you integrate OTel with a topology engine?</p>
</li>
<li data-start="6856" data-end="6899">
<p data-start="6858" data-end="6899">How do service maps support SLO design?</p>
</li>
</ul>
<hr data-start="6901" data-end="6904">
<h2 data-start="6906" data-end="6921">🎯 Architect</h2>
<ul data-start="6922" data-end="7100">
<li data-start="6922" data-end="6980">
<p data-start="6924" data-end="6980">Design a multi-region topology visualization strategy.</p>
</li>
<li data-start="6981" data-end="7039">
<p data-start="6983" data-end="7039">How would you build a service map engine using traces?</p>
</li>
<li data-start="7040" data-end="7100">
<p data-start="7042" data-end="7100">How do you correlate service-map topology with alerting?</p>
</li>
</ul>
<hr data-start="7102" data-end="7105">
<h1 data-start="7107" data-end="7139">1️⃣2️⃣ <strong data-start="7116" data-end="7139">Your Learning Notes</strong></h1>
<pre class="overflow-visible!" data-start="7141" data-end="7328"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>What </span><span><span class="hljs-keyword">new</span></span><span> thing did I learn today?
What service map tool </span><span><span class="hljs-keyword">do</span></span><span> I want to </span><span><span class="hljs-keyword">try</span></span><span>?
Which dependency issues exist in my environment?
How can I visualise upstream/downstream failures better?</span></span></code></div></div></pre>