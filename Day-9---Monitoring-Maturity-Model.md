📘 Day 9 — Distributed Tracing Deep Dive: Spans, Context Propagation, Trace Trees, Sampling, Flame Graphs
🎯 Learning Objectives

By the end of Day 9, you will understand:

What distributed tracing is

How traces, spans, and context propagation work

How to interpret trace trees and flame graphs

How distributed tracing enables root-cause analysis

How sampling strategies impact performance and cost

How OpenTelemetry standardizes tracing

How modern tools (Jaeger, Zipkin, Tempo, Datadog, App Insights, X-Ray) use it

This is one of the most important concepts in observability.

1️⃣ What Is Distributed Tracing?

Distributed tracing tracks a single user request as it travels across multiple components:

Frontend → API Gateway → Microservice A → Microservice B → Database


It captures:

Latency at each step

Errors

Retries

Downstream failures

The exact path taken

Full causal chain

It answers the key question:

“Where is the request actually slowing or failing?”

2️⃣ Key Concepts in Distributed Tracing
✔ Trace

A trace represents the full journey of a request.

Example:

trace_id = 8d12fe9b456c7a1234b987ac444e1a21

✔ Span

A span represents one operation inside a trace.

Examples:

POST /checkout

SELECT * FROM orders

paymentService.authorize()

Each span contains:

start time

end time

latency

status (OK/ERROR)

attributes (db.system, http.method, messaging.system, etc.)

parent span ID

✔ Span Tree / Trace Tree

Visual representation of how spans connect:

Span A (Frontend)
 ├── Span B (API Gateway)
 │     ├── Span C (Auth)
 │     └── Span D (Cart)
 └── Span E (Logging)


You immediately see:

bottlenecks

error paths

downstream issues

dependency impact

✔ Context Propagation

The most important mechanism in tracing.

When Service A calls Service B, it must pass:

trace_id

span_id

sampling decision

metadata

Standard header:

traceparent: 00-fbc92f3577b3ab1a2dce912d0e0e4736-00f067aa0ba9bbd7-01


Without propagation → traces break.

3️⃣ Why Distributed Tracing Is Essential
🧠 1. Microservice Complexity

A single request may touch 15+ services.

🧠 2. Hard Performance Problems

Tracing reveals:

where latency is introduced

which service causes retries

why the DB is overloaded

🧠 3. Faster Root Cause Analysis (RCA)

Instead of guessing, you SEE:

slow span

failing dependency

retry loops

timeout paths

🧠 4. SLO/SLA Monitoring

p95/p99 latency comes directly from span timings.

🧠 5. Unified Observability

Tracing links:

logs

metrics

alerts

events

Using trace_id.

4️⃣ Visualization Techniques in Tracing
🔥 Flame Graph

Shows latency stacked horizontally.

Frontend: ████████
API:        ████
Payment:      ███████████
DB:                  ███


Immediately reveals:

hotspot

bottleneck span

🌊 Waterfall View

Timeline of spans:

0ms    Frontend
15ms   ├── API Gateway
20ms   │     ├── Auth
40ms   │     └── Cart
120ms  └── Payment Service

🔗 Service Dependency Graph

Generated from tracing data:

User → API → Orders → Payment → MySQL


Shows dependency chain & failure propagation.

5️⃣ Sampling Strategies (Critical for Production)

Tracing is expensive — you cannot record every request.

✔ Head-Based Sampling

Decide at request start.

Examples:

1% of traffic

0.1% of traffic

Pros:

lightweight
Cons:

may miss errors

✔ Tail-Based Sampling (Smarter)

Decide after seeing whether the request:

had error

had high latency

touched critical endpoint

Pros:

captures meaningful traces
Cons:

requires collector processing

✔ Dynamic Sampling

Increase sampling when:

incidents occur

unusual latency spikes happen

Common in Datadog, Honeycomb.

6️⃣ OpenTelemetry and Distributed Tracing

OTel standardizes tracing across all clouds and vendors.

Components:

✔ OTel SDK

Generates spans in:

Java

Python

.NET

Go

Node.js

PHP

Ruby

✔ OTel Collector

Receives → processes → exports traces.

✔ OTLP Exporter

Vendor-neutral exporter supporting:

Jaeger

Tempo

Zipkin

App Insights

CloudWatch

Datadog

Elastic

✔ Semantic Conventions

Example attributes:

http.method
http.route
db.system
db.statement
messaging.system
peer.service


Ensures consistent trace data across all ecosystems.

7️⃣ Hands-On Labs (Day 9)
🔧 Lab 1 — Run Jaeger Locally
docker run -d --name jaeger \
  -p 5775:5775/udp \
  -p 6831:6831/udp \
  -p 16686:16686 \
  jaegertracing/all-in-one:latest


Open UI:

http://localhost:16686

🔧 Lab 2 — Auto-Instrument a Python App
pip install opentelemetry-instrumentation
opentelemetry-instrument python app.py

🔧 Lab 3 — Export to Jaeger via Collector

Add to OTel Collector:

exporters:
  jaeger:
    endpoint: jaeger:14250

🔧 Lab 4 — Explore a Trace

In Jaeger:

select a service

choose a trace

inspect flame graph

identify bottleneck span

8️⃣ Real-World Incident Scenario
❌ Symptoms

Checkout API takes 4 seconds instead of 300ms.

🔍 Trace shows:

Frontend: 10ms

API Gateway: 20ms

Cart Service: 100ms

Payment Service: 2,900ms

DB: 800ms under Payment

🎯 Root Cause

Slow external payment provider causing DB retries → cascading latency.

🛠 Fix

Increase timeout

Add caching

Add circuit breaker

Reduce DB calls

Tracing reduces RCA from hours → minutes.

9️⃣ Interview Questions (Day 9)
Beginner

What is a trace?

What is a span?

What is context propagation?

Intermediate

Why do we need distributed tracing?

What is the difference between head- and tail-based sampling?

What is a flame graph?

Senior

How do you design a tracing strategy for microservices?

How do you enrich spans with metadata?

How do you correlate logs with traces?

Architect

Build a global tracing pipeline using OTel Collectors.

How would you implement tail sampling at scale?

How do you ensure consistent trace IDs across languages & teams?

🔟 Your Learning Notes
What I learned today:
Which tracing concept I understand best:
Where I will implement tracing in my environment:
Trace tools I want to test next:
Remaining questions: