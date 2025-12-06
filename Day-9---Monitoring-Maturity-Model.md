<h1 data-start="426" data-end="474"><strong data-start="428" data-end="472">📘 Day 9 — Distributed Tracing Deep Dive</strong></h1>
<h3 data-start="475" data-end="544"><em data-start="479" data-end="544">Spans, Context Propagation, Trace Trees, Sampling, Flame Graphs</em></h3>
<hr data-start="546" data-end="549">
<h2 data-start="551" data-end="569"><strong data-start="554" data-end="569">1. Overview</strong></h2>
<p data-start="570" data-end="756">Distributed tracing allows you to track a <strong data-start="612" data-end="630">single request</strong> as it flows through multiple services.<br data-start="669" data-end="672">
Useful for debugging microservices, identifying latency sources, and performing RCA.</p>
<hr data-start="758" data-end="761">
<h2 data-start="763" data-end="788"><strong data-start="766" data-end="788">2. Key Terminology</strong></h2>
<h3 data-start="790" data-end="803"><strong data-start="794" data-end="803">Trace</strong></h3>
<p data-start="804" data-end="849">A complete journey of a request.<br data-start="836" data-end="839">
Example:</p>
<pre class="overflow-visible!" data-start="850" data-end="899"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">Trace ID:</span></span><span> </span><span><span class="hljs-string">fbc6b2ef87d17cba8c40f389e1d3411</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="901" data-end="913"><strong data-start="905" data-end="913">Span</strong></h3>
<p data-start="914" data-end="965">A single operation within a trace.<br data-start="948" data-end="951">
Each span has:</p>
<ul data-start="966" data-end="1063">
<li data-start="966" data-end="977">
<p data-start="968" data-end="977">span_id</p>
</li>
<li data-start="978" data-end="996">
<p data-start="980" data-end="996">parent_span_id</p>
</li>
<li data-start="997" data-end="1015">
<p data-start="999" data-end="1015">start/end time</p>
</li>
<li data-start="1016" data-end="1028">
<p data-start="1018" data-end="1028">duration</p>
</li>
<li data-start="1029" data-end="1039">
<p data-start="1031" data-end="1039">status</p>
</li>
<li data-start="1040" data-end="1063">
<p data-start="1042" data-end="1063">metadata (attributes)</p>
</li>
</ul>
<h3 data-start="1065" data-end="1095"><strong data-start="1069" data-end="1095">Span Tree (Trace Tree)</strong></h3>
<pre class="overflow-visible!" data-start="1096" data-end="1211"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">Span</span></span><span> </span><span><span class="hljs-variable">A</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">Frontend</span></span><span><span class="hljs-punctuation">)</span></span><span>
 ├── </span><span><span class="hljs-built_in">Span</span></span><span> </span><span><span class="hljs-variable">B</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">API</span></span><span><span class="hljs-punctuation">)</span></span><span>
 │     ├── </span><span><span class="hljs-built_in">Span</span></span><span> </span><span><span class="hljs-built_in">C</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">Auth</span></span><span><span class="hljs-punctuation">)</span></span><span>
 │     └── </span><span><span class="hljs-built_in">Span</span></span><span> </span><span><span class="hljs-built_in">D</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">Cart</span></span><span><span class="hljs-punctuation">)</span></span><span>
 └── </span><span><span class="hljs-built_in">Span</span></span><span> </span><span><span class="hljs-built_in">E</span></span><span> </span><span><span class="hljs-punctuation">(</span></span><span><span class="hljs-variable">Logging</span></span><span><span class="hljs-punctuation">)</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1213" data-end="1240"><strong data-start="1217" data-end="1240">Context Propagation</strong></h3>
<p data-start="1241" data-end="1305">Ensures trace continuity across services using W3C TraceContext.</p>
<p data-start="1307" data-end="1327">Example HTTP header:</p>
<pre class="overflow-visible!" data-start="1328" data-end="1404"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1406" data-end="1409">
<h2 data-start="1411" data-end="1457"><strong data-start="1414" data-end="1457">3. Why Distributed Tracing Is Important</strong></h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Benefit | Explanation
-- | --
End-to-end visibility | See every service involved in a request
Latency attribution | Identify slow components
Dependency understanding | Map how services communicate
RCA | Faster root-cause detection
Reduces MTTR | Immediate bottleneck identification

</div></div>
<hr data-start="3813" data-end="3816">
<h2 data-start="3818" data-end="3841"><strong data-start="3821" data-end="3841">9. Hands-On Labs</strong></h2>
<h3 data-start="3843" data-end="3877"><strong data-start="3847" data-end="3877">Lab 1 — Run Jaeger Locally</strong></h3>
<pre class="overflow-visible!" data-start="3878" data-end="3970"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker run -d --name jaeger \
 -p 16686:16686 \
 jaegertracing/all-in-one:latest
</span></span></code></div></div></pre>
<p data-start="3971" data-end="4013">Open Jaeger UI:<br data-start="3986" data-end="3989">
<code data-start="3989" data-end="4013">http://localhost:16686</code></p>
<hr data-start="4015" data-end="4018">
<h3 data-start="4020" data-end="4072"><strong data-start="4024" data-end="4072">Lab 2 — Auto-Instrument a Python Application</strong></h3>
<pre class="overflow-visible!" data-start="4073" data-end="4165"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install opentelemetry-instrumentation
opentelemetry-instrument python app.py
</span></span></code></div></div></pre>
<hr data-start="4167" data-end="4170">
<h3 data-start="4172" data-end="4228"><strong data-start="4176" data-end="4228">Lab 3 — Send Traces to Jaeger via OTel Collector</strong></h3>
<p data-start="4229" data-end="4246">Collector config:</p>
<pre class="overflow-visible!" data-start="4247" data-end="4306"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">exporters:</span></span><span>
  </span><span><span class="hljs-attr">jaeger:</span></span><span>
    </span><span><span class="hljs-attr">endpoint:</span></span><span> </span><span><span class="hljs-string">jaeger:14250</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4308" data-end="4311">
<h3 data-start="4313" data-end="4351"><strong data-start="4317" data-end="4351">Lab 4 — Visualize Flame Graphs</strong></h3>
<p data-start="4352" data-end="4365">In Jaeger UI:</p>
<ul data-start="4366" data-end="4446">
<li data-start="4366" data-end="4386">
<p data-start="4368" data-end="4386">Select a service</p>
</li>
<li data-start="4387" data-end="4402">
<p data-start="4389" data-end="4402">View traces</p>
</li>
<li data-start="4403" data-end="4446">
<p data-start="4405" data-end="4446">Open “Flame Graph” and “Trace Timeline”</p>
</li>
</ul>
<hr data-start="4448" data-end="4451">
<h2 data-start="4453" data-end="4482"><strong data-start="4456" data-end="4482">10. Real-World Example</strong></h2>
<p data-start="4484" data-end="4524"><strong data-start="4484" data-end="4494">Issue:</strong> Checkout API slow (4 seconds)</p>
<p data-start="4526" data-end="4546"><strong data-start="4526" data-end="4546">Trace Breakdown:</strong></p>
<ul data-start="4547" data-end="4664">
<li data-start="4547" data-end="4568">
<p data-start="4549" data-end="4568">API Gateway: 20ms</p>
</li>
<li data-start="4569" data-end="4591">
<p data-start="4571" data-end="4591">Cart Service: 80ms</p>
</li>
<li data-start="4592" data-end="4623">
<p data-start="4594" data-end="4623">Payment Service: <strong data-start="4611" data-end="4621">2900ms</strong></p>
</li>
<li data-start="4624" data-end="4664">
<p data-start="4626" data-end="4664">Database (inside Payment): <strong data-start="4653" data-end="4662">800ms</strong></p>
</li>
</ul>
<p data-start="4666" data-end="4738"><strong data-start="4666" data-end="4681">Root Cause:</strong> Slow downstream payment provider + inefficient DB query.</p>
<p data-start="4740" data-end="4782">Tracing → found root cause in <strong data-start="4770" data-end="4781">minutes</strong>.</p>
<hr data-start="4784" data-end="4787">
<h2 data-start="4789" data-end="4819"><strong data-start="4792" data-end="4819">11. Interview Questions</strong></h2>
<h3 data-start="4821" data-end="4837"><strong data-start="4825" data-end="4837">Beginner</strong></h3>
<ul data-start="4838" data-end="4900">
<li data-start="4838" data-end="4858">
<p data-start="4840" data-end="4858">What is a trace?</p>
</li>
<li data-start="4859" data-end="4878">
<p data-start="4861" data-end="4878">What is a span?</p>
</li>
<li data-start="4879" data-end="4900">
<p data-start="4881" data-end="4900">What is a trace ID?</p>
</li>
</ul>
<h3 data-start="4902" data-end="4922"><strong data-start="4906" data-end="4922">Intermediate</strong></h3>
<ul data-start="4923" data-end="5022">
<li data-start="4923" data-end="4964">
<p data-start="4925" data-end="4964">Why is context propagation important?</p>
</li>
<li data-start="4965" data-end="4999">
<p data-start="4967" data-end="4999">Explain head vs tail sampling.</p>
</li>
<li data-start="5000" data-end="5022">
<p data-start="5002" data-end="5022">What is a span tree?</p>
</li>
</ul>
<h3 data-start="5024" data-end="5038"><strong data-start="5028" data-end="5038">Senior</strong></h3>
<ul data-start="5039" data-end="5164">
<li data-start="5039" data-end="5094">
<p data-start="5041" data-end="5094">How do you integrate tracing with logs and metrics?</p>
</li>
<li data-start="5095" data-end="5127">
<p data-start="5097" data-end="5127">How can tracing reduce MTTR?</p>
</li>
<li data-start="5128" data-end="5164">
<p data-start="5130" data-end="5164">How do retries show up in tracing?</p>
</li>
</ul>
<h3 data-start="5166" data-end="5183"><strong data-start="5170" data-end="5183">Architect</strong></h3>
<ul data-start="5184" data-end="5349">
<li data-start="5184" data-end="5235">
<p data-start="5186" data-end="5235">Design a tracing pipeline using OTel Collector.</p>
</li>
<li data-start="5236" data-end="5283">
<p data-start="5238" data-end="5283">Role of semantic conventions in large orgs.</p>
</li>
<li data-start="5284" data-end="5349">
<p data-start="5286" data-end="5349">How to implement distributed tracing across 500+ microservices.</p>
</li>
</ul>
<hr data-start="5351" data-end="5354">
<h2 data-start="5356" data-end="5381"><strong data-start="5359" data-end="5381">12. Learning Notes</strong></h2>
<pre class="overflow-visible!" data-start="5382" data-end="5529"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">•</span></span><span> </span><span><span class="hljs-attr">Key learnings from Day 9:</span></span><span>
</span><span><span class="hljs-string">•</span></span><span> </span><span><span class="hljs-attr">Concepts I need to revisit:</span></span><span>
</span><span><span class="hljs-string">•</span></span><span> </span><span><span class="hljs-attr">Tools I will test:</span></span><span>
</span><span><span class="hljs-string">•</span></span><span> </span><span><span class="hljs-attr">How tracing can help my project:</span></span><span>
</span><span><span class="hljs-string">•</span></span><span> </span><span><span class="hljs-attr">Questions I still have:</span></span><span>
</span></span></code></div></div></pre>
