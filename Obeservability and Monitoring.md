# Observability and Monitoring

## 1. Introduction

Observability helps us understand the inside state of a system by using its output.

Monitoring checks system health by collecting and comparing important values.

## 2. Purpose

- Find problems quickly
- Improve system performance
- Reduce downtime
- Help teams make better decisions
- Understand how users experience the system

## 3. Working Principle

The system collects data, sends it to a monitoring tool, creates alerts, and shows results on a dashboard.

### Main Steps

1. Collect data
2. Store data
3. Analyze data
4. Create alerts
5. Show information in a dashboard

## 4. Architecture

```text
Applications and Servers
          |
          v
Metrics, Logs, and Traces
          |
          v
Collection Agent
          |
          v
Data Storage
          |
          v
Dashboard + Alert System
          |
          v
Developer or Operations Team
```

## 5. Components

- **Metrics:** Numbers such as CPU, memory, and response time
- **Logs:** Records of system events and errors
- **Traces:** Follow a request through many services
- **Dashboards:** Show the system status visually
- **Alerts:** Inform the team when there is a problem
- **Data storage:** Keeps monitoring data for analysis

## 6. Data Connection

Monitoring systems collect data from:

- Servers
- Applications
- Databases
- Networks
- APIs
- Cloud services

The main data types are metrics, logs, and traces.

## 7. Technology Stack

Possible tools and platforms:

- **Metrics:** Prometheus
- **Dashboards:** Grafana
- **Logs:** Elasticsearch, Logstash, and Kibana
- **Tracing:** Jaeger or OpenTelemetry
- **Cloud monitoring:** AWS CloudWatch or Azure Monitor
- **Alerts:** Alertmanager or PagerDuty

## 8. Integration

- Integrate monitoring tools with applications.
- Send alerts to email, Slack, or Microsoft Teams.
- Connect dashboards with cloud and database platforms.
- Use one common format for metrics and logs.

## 9. Real-World Usage

### Example 1: Online Shopping Website

Monitor page speed, order failures, server CPU, and database errors.

### Example 2: Online Banking

Monitor login failures, transaction errors, and suspicious activity.

### Example 3: Health Application

Monitor API delays, server status, and data access problems.

## 10. Practical Demonstration

1. Start a sample application.
2. Add a monitoring agent.
3. Collect CPU, memory, and request metrics.
4. Create a Grafana dashboard.
5. Set an alert for high CPU usage.
6. Stop or overload the application.
7. Check the dashboard and alert.

## 11. Challenges

- Too much data
- High storage cost
- False alerts
- Different tools and data formats
- Security and privacy risks
- Alert fatigue
- Complex system setup

## 12. Future

- Artificial intelligence for automatic problem detection
- Predictive monitoring
- Automatic fixing of common errors
- Better cloud monitoring
- Unified monitoring for logs, metrics, and traces

## Mandatory Practical Assignment

### 1. Architecture Diagram

Create a simple diagram using the architecture above.

### 2. Real-World Case Study

Choose one business and explain:

- What system is monitored
- Which data is collected
- How alerts are created
- How problems are solved

### 3. Practical Demonstration

Show one working monitoring example.

### 4. Alternative Technology Comparison

| Feature | Prometheus + Grafana | AWS CloudWatch |
|---|---|---|
| Cost | Open source, but server cost | Pay for usage |
| Setup | Manual setup | Easy in AWS |
| Dashboard | Grafana | CloudWatch |
| Best for | Multi-platform systems | AWS systems |

### 5. Technical Interview Questions

**1. What is observability?**

It is the ability to understand a system's state by using metrics, logs, and traces.

**2. What is monitoring?**

It is the regular checking of system health and performance.

**3. What are the three types of observability data?**

Metrics, logs, and traces.

**4. What is an alert?**

An alert is a message that tells the team when a value or system status becomes abnormal.

**5. What is the difference between monitoring and observability?**

Monitoring checks known problems. Observability helps find known and unknown problems.

### 6. Five Audience Questions

1. What happens if monitoring is not used?
2. How do dashboards help a team?
3. Why should alerts have clear limits?
4. What is the difference between a log and a metric?
5. Can monitoring prevent all failures?