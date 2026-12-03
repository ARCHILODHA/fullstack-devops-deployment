# OpenTelemetry

## What is OpenTelemetry?

OpenTelemetry (OTel) is an open-source observability framework used to generate, collect, and export telemetry data from applications.

It supports three major types of telemetry:

- Logs
- Metrics
- Traces

## Why OpenTelemetry?

Modern applications use multiple services and technologies.

OpenTelemetry provides a standardized way to collect telemetry data across these environments.

## Main Components

### 1. APIs

Provide interfaces for instrumenting applications.

### 2. SDKs

Implement telemetry collection and processing.

### 3. Instrumentation

Automatically or manually generates telemetry data.

### 4. OpenTelemetry Collector

Receives, processes, and exports telemetry data.

## OpenTelemetry Architecture

Application
     |
     v
OpenTelemetry SDK
     |
     v
OpenTelemetry Collector
     |
     v
Backend Platform

## Popular Backends

- Jaeger
- Prometheus
- Grafana
- Elasticsearch

## Advantages

- Vendor-neutral observability.
- Supports distributed tracing.
- Collects metrics and logs.
- Works across different programming languages.
- Integrates with multiple monitoring platforms.

## Key Points

OpenTelemetry provides a standard approach to collecting telemetry data and helps organizations avoid depending on a single observability vendor.
