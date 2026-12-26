# Restful Booker API – Performance Testing with JMeter

## 1. Project Overview

This project demonstrates API performance testing using Apache JMeter and the Restful Booker public demo API.

The objective is to build a reusable performance testing framework with parameterized test data, response assertions, concurrent virtual users, command-line execution, and HTML reporting.

**Target API:** https://restful-booker.herokuapp.com/

## 2. Tools & Technologies

- Apache JMeter 5.6.3
- REST API
- CSV Data Set Config
- JSON Assertion
- HTTP Request Sampler
- Constant Timer
- JTL Results
- HTML Dashboard
- Git & GitHub

## 3. Project Structure

```text
jmeter-performance-testing/
│
├── test-plans/
│   └── RestfulBooker_Performance.jmx
│
├── data/
│   └── booking_ids.csv
│
├── results/
│   └── results.jtl
│
├── reports/
│   └── html-report/
│       └── index.html
│
└── README.md
```

## 4. Test Scenarios

### Scenario 1: GET Booking

- Retrieve booking IDs from the CSV file.
- Send GET requests to the booking endpoint.
- Validate HTTP response status.
- Verify the JSON response.

### Scenario 2: GET Booking Details

- Retrieve individual booking details.
- Validate the response code.
- Verify required JSON properties, including:
  - firstname

## 5. Test Configuration

| Configuration | Value |
|---|---|
| Virtual Users | 10 |
| Ramp-up Period | 10 seconds |
| Loop Count | 5 |
| HTTP Requests | 2 per iteration |
| Constant Timer | 1000 ms |
| Expected Total Samples | 100 |

## 6. Test Data Management

Booking IDs are maintained in `data/booking_ids.csv`.

JMeter uses CSV Data Set Config to dynamically read booking IDs and pass them into HTTP request paths.

This avoids hardcoding booking IDs in the test plan.

## 7. Assertions

The test plan includes:

- HTTP response code validation (200).
- JSON response validation.
- JSONPath assertions to verify required response properties.

## 8. Running the Test

### GUI Mode

1. Open Apache JMeter.
2. Load `test-plans/RestfulBooker_Performance.jmx`.
3. Run the test using the Start button.
4. Review results using View Results Tree.

### Non-GUI Mode

Execute the following command from the JMeter `bin` directory:

```cmd
jmeter.bat -n -t "D:\jmeter-performance-testing\test-plans\RestfulBooker_Performance.jmx" -l "D:\jmeter-performance-testing\results\results.jtl" -e -o "D:\jmeter-performance-testing\reports\html-report"
```

Open the generated HTML report:

`reports/html-report/index.html`

Note: Ensure the results file and report output directory are cleared before generating a fresh report.

## 9. Performance Test Results

The following results were recorded during the test execution:

| Metric | Result |
|---|---:|
| Total Samples | 100 |
| Average Response Time | 486 ms |
| Minimum Response Time | 220 ms |
| Maximum Response Time | 2605 ms |
| Throughput | 4.2 requests/sec |
| Error Count | 0 |
| Error Percentage | 0.00% |
| Test Duration | 24 seconds |

### Results Summary

The test completed successfully with 100 recorded samples and no failed requests.

The average response time was 486 ms. The maximum recorded response time was 2605 ms.

These results represent a small demonstration load test and should not be interpreted as a production capacity benchmark.

## 10. Reports

The HTML dashboard provides:

- Request statistics
- Response time analysis
- Throughput metrics
- Error percentage
- Response time percentiles
- Performance graphs

## 11. Disclaimer

This project uses the Restful Booker public demo API for testing and learning purposes.

The test was executed with a limited load of 10 virtual users to demonstrate JMeter performance testing practices.

---

**Author:** Sameer Sattar

**Project:** QA Engineer Assignment – Part 3: Performance Testing