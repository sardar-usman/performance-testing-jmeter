# Halal API Performance Testing with JMeter

Performance testing suite for a Halal Certification Platform's backend APIs, built using Apache JMeter 5.6.3.

## Overview

This project covers end-to-end **load testing** of a Halal certification management system. The goal is to validate system stability under peak load, measure response times and throughput, and identify bottlenecks across critical API workflows.

### APIs Under Test

- User Authentication (Login Authority User)
- Sign Document (Halal, Health, Origin, Invoice, Additional)
- Upload Document (Halal, Health, Origin, Invoice, Additional)
- Generate Certificates (Halal, Health, Origin, Invoice)
- Create Authorities
- Get Authority Profile & Dashboard Statistics

## Test Plan Architecture

```
setUp Thread Group (1 thread)
  └── Login Authority → Extract JWT → Store as global property (props.put)

Thread Group 1-8 (1-100 threads each)
  ├── Login / Reuse token via ${__P(ACCESS_TOKEN)}
  ├── API Requests (Sign, Upload, Generate, Create, Get)
  ├── JSON Extractors (dynamic correlation)
  └── Assertions & Listeners (Summary Report, View Results Tree)
```

- **setUp Thread Group** — Handles initial authentication and stores access tokens globally using `props.put()` for cross-thread-group sharing
- **8 Independent Thread Groups** — Each targets a different scenario with varying thread counts (1-100) and ramp-up periods
- **Dynamic Data** — Uses JMeter functions (`${__UUID()}`, `${__P()}`) and JavaFaker for realistic test data generation
- **Token Management** — JSON Extractor captures JWT tokens; JSR223 PostProcessors (Groovy) share tokens across thread groups via JMeter properties

## Performance Test Results

### Load Test 1 — 20 Concurrent Users

| API Name | Users | Target Response Time | Actual Response Time | Error % | Status |
|---|---|---|---|---|---|
| Login Authority User | 20 | 0 - 5 sec | 0.419 sec | 0% | **Pass** |
| Sign Document - Halal | 20 | 0 - 5 sec | 1.059 sec | 0% | **Pass** |
| Sign Document - Health | 20 | 0 - 5 sec | 0.670 sec | 0% | **Pass** |
| Sign Document - Origin | 20 | 0 - 5 sec | 0.486 sec | 0% | **Pass** |
| Sign Document - Invoice | 20 | 0 - 5 sec | 0.399 sec | 0% | **Pass** |
| Sign Document - Additional | 20 | 0 - 5 sec | 0.845 sec | 0% | **Pass** |
| Upload File - Halal | 20 | 0 - 5 sec | 1.997 sec | 0% | **Pass** |
| Upload File - Health | 20 | 0 - 5 sec | 0.823 sec | 0% | **Pass** |
| Upload File - Origin | 20 | 0 - 5 sec | 0.631 sec | 0% | **Pass** |
| Upload File - Invoice | 20 | 0 - 5 sec | 0.498 sec | 0% | **Pass** |
| Upload Document - Additional | 20 | 0 - 5 sec | 0.757 sec | 0% | **Pass** |
| Generate Certificate | 20 | 0 - 5 sec | 1.395 sec | 0% | **Pass** |

**Summary (20 Users):** Average response time 832ms | 0% error rate | Total throughput: 19.48 req/sec

### Load Test 2 — 50 Concurrent Users

| API Name | Users | Target Response Time | Actual Response Time | Error % | Status |
|---|---|---|---|---|---|
| Login Authority User | 50 | 0 - 5 sec | 1.079 sec | 0% | **Pass** |
| Sign Document - Halal | 50 | 0 - 5 sec | 2.595 sec | 0% | **Pass** |
| Sign Document - Health | 50 | 0 - 5 sec | 1.504 sec | 0% | **Pass** |
| Sign Document - Origin | 50 | 0 - 5 sec | 0.741 sec | 0% | **Pass** |
| Sign Document - Invoice | 50 | 0 - 5 sec | 0.500 sec | 0% | **Pass** |
| Sign Document - Additional | 50 | 0 - 5 sec | 0.744 sec | 0% | **Pass** |
| Upload File - Halal | 50 | 0 - 5 sec | 1.535 sec | 0% | **Pass** |
| Upload File - Health | 50 | 0 - 5 sec | 1.708 sec | 0% | **Pass** |
| Upload File - Origin | 50 | 0 - 5 sec | 1.554 sec | 0% | **Pass** |
| Upload File - Invoice | 50 | 0 - 5 sec | 1.199 sec | 0% | **Pass** |
| Upload Document - Additional | 50 | 0 - 5 sec | 2.700 sec | 0% | **Pass** |
| Generate Certificate | 50 | 0 - 5 sec | 2.154 sec | 0% | **Pass** |

**Summary (50 Users):** Average response time 1,501ms | 0% error rate | Total throughput: 27.32 req/sec

### Key Observations

- **0% error rate** maintained across all endpoints at both 20 and 50 concurrent users
- All APIs responded **well within the 5-second SLA** target
- Response time degradation when scaling from 20 to 50 users:
  - **Sign Document - Halal**: 1.059s → 2.595s (+145%) — highest relative increase
  - **Upload Document - Additional**: 0.757s → 2.700s (+257%) — most significant degradation
  - **Login Authority**: 0.419s → 1.079s (+157%)
- **Generate Certificate** remained stable: 1.395s → 2.154s (+54%) despite 2.5x the load
- Fastest endpoint: **Sign Document - Invoice** (0.399s at 20 users, 0.500s at 50 users)
- Slowest endpoint: **Upload Document - Additional** (2.700s at 50 users) — likely due to file I/O overhead

## Key Features

- RSA-encrypted credential handling for secure authentication
- Cross-thread-group token sharing via JMeter properties
- File upload testing with digital signature verification
- Batch certificate generation (Halal, Health, Origin, Invoice)
- Dynamic test data using JavaFaker (Groovy)
- Parameterized with CSV Data Set Config support

## Prerequisites

- [Apache JMeter 5.6.3+](https://jmeter.apache.org/download_jmeter.cgi)
- JavaFaker plugin (for dynamic data generation)
- Java 8+

## Setup

1. Clone this repository
2. Open the `.jmx` file in JMeter
3. Update the following placeholders with your own values:
   - Encrypted credentials in login request bodies
   - File paths in file upload samplers (`data/sample-cert.pdf`)
   - CSV data file path if using CSV-driven tests (`data/users.csv`)

## Running Tests

```bash
# GUI mode (for debugging)
jmeter -t "Halal API's Performance Testing..jmx"

# Non-GUI mode (for actual load testing)
jmeter -n -t "Halal API's Performance Testing..jmx" -l results.jtl -e -o reports/
```

## Technologies

- Apache JMeter 5.6.3
- Groovy (JSR223 scripting)
- JavaFaker
- REST APIs (JSON over HTTPS)
