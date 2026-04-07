# ⚡ API Load Testing with JMeter

> Performance and load testing on public REST APIs using Apache JMeter.

![JMeter](https://img.shields.io/badge/JMeter-5.6+-D22128?logo=apachejmeter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

This project demonstrates **load, stress, and volume testing** on a public REST API using Apache JMeter. It validates API performance under different levels of concurrent users and measures response times, throughput, and error rates.

### Test Scenarios

| Scenario | Users | Ramp-up | Duration | Goal |
|----------|-------|---------|----------|------|
| Smoke Test | 1 | 1s | 10s | Verify API responds correctly |
| Load Test | 50 | 10s | 60s | Measure baseline performance |
| Stress Test | 200 | 20s | 120s | Find breaking point |

### API Under Test

[JSONPlaceholder](https://jsonplaceholder.typicode.com) — Free fake REST API for testing.

Endpoints tested:
- `GET /users` — List all users
- `GET /posts` — List all posts
- `GET /posts/{id}` — Get single post
- `POST /posts` — Create a post

---

## Project Structure

```
jmeter-api-load-tests/
├── README.md
├── .gitignore
├── test-plans/
│   ├── smoke_test.jmx           # Smoke test (1 user)
│   ├── load_test.jmx            # Load test (50 users)
│   └── stress_test.jmx          # Stress test (200 users)
├── results/                     # JMeter CSV results (gitignored)
└── reports/                     # HTML reports (gitignored)
```

---

## Prerequisites

1. Install [Java JDK 8+](https://adoptium.net/)
2. Download [Apache JMeter 5.6+](https://jmeter.apache.org/download_jmeter.cgi)
3. Add JMeter `bin/` folder to your system PATH

Verify installation:

```bash
jmeter --version
```

---

## How to Run

### GUI Mode (for designing/debugging)

```bash
jmeter -t test-plans/smoke_test.jmx
```

### CLI Mode (for actual tests — recommended)

```bash
# Smoke test
jmeter -n -t test-plans/smoke_test.jmx -l results/smoke_results.csv -e -o reports/smoke

# Load test
jmeter -n -t test-plans/load_test.jmx -l results/load_results.csv -e -o reports/load

# Stress test
jmeter -n -t test-plans/stress_test.jmx -l results/stress_results.csv -e -o reports/stress
```

### View HTML Report

Open `reports/<test_name>/index.html` in your browser after running a test.

---

## Key Metrics to Analyze

| Metric | What it tells you |
|--------|------------------|
| **Avg Response Time** | How fast the API responds on average |
| **90th Percentile** | 90% of requests complete within this time |
| **Throughput** | Requests per second the API handles |
| **Error Rate** | Percentage of failed requests |
| **Min/Max Response** | Best and worst case response times |

---

## How to Create Your Own Test Plans

### Step 1: Open JMeter GUI

```bash
jmeter
```

### Step 2: Create a Thread Group

- Right-click **Test Plan** > Add > Threads > **Thread Group**
- Set: Number of Threads (users), Ramp-Up Period, Loop Count

### Step 3: Add HTTP Request

- Right-click **Thread Group** > Add > Sampler > **HTTP Request**
- Server: `jsonplaceholder.typicode.com`
- Path: `/users`
- Method: `GET`

### Step 4: Add Listeners

- Right-click **Thread Group** > Add > Listener > **View Results Tree**
- Right-click **Thread Group** > Add > Listener > **Summary Report**
- Right-click **Thread Group** > Add > Listener > **Aggregate Report**

### Step 5: Add Assertions

- Right-click **HTTP Request** > Add > Assertions > **Response Assertion**
- Set: Response Code = 200

### Step 6: Save and Run

Save as `.jmx` in `test-plans/` and run from CLI.

---

## Tech Stack

- **Apache JMeter 5.6+** — Load testing tool
- **Java 8+** — JMeter runtime
- **JSONPlaceholder API** — Test target

---

## Author

**Fabiana Grisel Gonzalez**
Data Quality Engineer | Data Science Student @ UNDEC

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fabiana%20Grisel%20González-0077B5?logo=linkedin)](https://www.linkedin.com/in/fabiana-grisel-gonzalez)
[![GitHub](https://img.shields.io/badge/GitHub-Grisel86-181717?logo=github)](https://github.com/Grisel86)

---

## License

MIT License
