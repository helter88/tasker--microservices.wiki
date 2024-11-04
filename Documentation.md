# Observability & Monitoring 📎 

## What is the difference between monitoring & observability?

1. Monitoring:
- Definition: Monitoring is the process of collecting and analyzing pre-defined metrics and logs to understand the health, performance, and behavior of a system.
- Scope: Monitoring typically focuses on known problems or performance indicators. It involves setting up alerts and thresholds on known metrics (e.g., CPU usage, memory consumption, request latency).
- Approach: It's reactive - you monitor based on specific, predefined metrics and alert when something goes wrong (e.g., if disk usage exceeds 80%, trigger an alert).
- Use case: It's useful for detecting failures or performance bottlenecks and getting notified when a system component doesn't behave as expected.
- Example: Setting up a dashboard to monitor the number of HTTP requests per second and error rates on a web server, triggering alerts if error rates exceed a threshold.
2. Observability:
- Definition: Observability is a broader concept that refers to the ability to understand the internal state of a system by examining its outputs, such as logs, metrics, and traces.
- Scope: Observability enables you to explore unknowns and diagnose issues even when you don’t know what to look for in advance. It's about providing deep insights into the system.
- Approach: It's proactive—designed to help you understand how and why a system behaves the way it does, especially in complex, distributed environments. Observability focuses on three pillars:
  - Metrics (quantitative measures like CPU, memory usage)
  - Logs (raw event data that captures details of operations)
  - Traces (detailed paths taken by requests as they propagate through services)
- Use case: Useful for debugging complex issues, especially in dynamic systems where unknown failure modes can occur, and predefined monitoring is not enough.
- Example: Using distributed tracing to track a request through various microservices, identifying bottlenecks or failure points in systems where predefined monitoring alerts might not exist.

| Aspect  	| Monitoring   	| Observability  	|
|---	|---	|---	|
| Focus  	| Known issues, predefined metrics, alerts  	|  Unknown issues, deep insights into system behavior 	|
| Approach  	| Reactive  	| Proactive  	|
| Goal  	| To detect failures and notify when things go wrong  	| To understand why something went wrong and debug it  	|
| Use Case  	| Health and uptime monitoring  	| Complex problem-solving and debugging  	|
| Data Types  	| Mostly metrics and logs  	| Metrics, logs, and traces  	|
| Scope  	| Narrow, specific metrics and thresholds  	|  Broad, covers all possible states of the system 	|

## SLOs for REST endpoints 📈 

### Operational Metrics 

- Pass Rate
- Error Rate
- Effective Pass Rate
- RPM (Request Per Minute)
- Median Latency
- Availability

### Adoption Metrics 

- Unique API consumers
- Time to first call
- API usage growth

## SLOs for product 📈 

- CPU usage
- Memory usage
- Top Customer by API uage

## Resources 📃 

https://www.moesif.com/blog/technical/api-metrics/API-Metrics-That-Every-Platform-Team-Should-be-Tracking/
https://apimetrics.io/understanding-api/api-kpis/
https://www.atlassian.com/pl/incident-management/kpis/sla-vs-slo-vs-sli
https://www.nginx.com/blog/which-12-metrics-to-monitor-for-a-successful-api-strategy/
