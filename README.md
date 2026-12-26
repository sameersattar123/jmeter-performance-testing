# Restful Booker API – Performance Testing Framework

## 1. Project Overview

This project demonstrates API performance testing using **Apache JMeter 5.6.3** and the Restful Booker public demo API.

The objective is to build a reusable performance testing framework covering API testing, test data parameterization, response assertions, concurrent virtual users, command-line execution, and HTML performance reporting.

**Target API:** https://restful-booker.herokuapp.com/

## 2. Tools & Technologies

- Apache JMeter 5.6.3
- REST API
- HTTP Request Sampler
- CSV Data Set Config
- JSON Assertion
- Response Assertion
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
├── test-data/
│   └── booking_ids.csv
│
├── results/
│   └── results.jtl
│
├── reports/
│   └── html-report/
│       ├── index.html
│       └── supporting report files
│
└── README.md
```

## 4. Test Scenarios

### Scenario 1: GET Booking

- Retrieve booking IDs dynamically from the CSV file.
- Send GET requests to the booking endpoint.
- Validate HTTP response status codes.
- Verify the JSON response structure.

### Scenario 2: GET Booking Details

- Retrieve individual booking details using booking IDs.
- Validate HTTP response codes.
- Verify required JSON properties:
  - firstname

## 5. Test Configuration

The performance test was configured with the following parameters:

| Configuration | Value |
|---|---|
| Virtual Users (Threads) | 10 |
| Ramp-up Period | 10 seconds |
| Loop Count | 5 |
| HTTP Request Samplers | 2 |
| Constant Timer | 1000 ms |
| Expected Total Samples | 100 |

**Total Requests Calculation:**

10 Virtual Users × 5 Iterations × 2 HTTP Requests = 100 Requests.

## 6. Test Data Management

Booking IDs are maintained in `test-data/booking_ids.csv`.

JMeter uses **CSV Data Set Config** to read booking IDs dynamically and pass them into HTTP request paths.

Example:

```text
/booking/${bookingid}
```

This approach avoids hardcoding booking IDs in the test plan and makes test data management easier.

## 7. Assertions and Validations

The test plan includes:

- HTTP Response Assertion to validate status code 200.
- JSON Assertion to verify response properties.
- JSONPath expressions to validate required fields.
- Response validation for booking details.

These assertions help identify unexpected API responses during test execution.

## 8. Running the Performance Test

### A. GUI Mode

1. Open Apache JMeter.
2. Load `test-plans/RestfulBooker_Performance.jmx`.
3. Verify the CSV Data Set Config file path.
4. Configure the Thread Group if necessary.
5. Click the Start button.
6. Review results using View Results Tree.

### B. Non-GUI Mode (Command Line)

Non-GUI execution is used to run performance tests without opening the JMeter interface.

Open Command Prompt and navigate to the Apache JMeter `bin` directory.

Execute the following command, replacing the project path if necessary:

```cmd
jmeter.bat -n -t "D:\jmeter-performance-testing\test-plans\RestfulBooker_Performance.jmx" -l "D:\jmeter-performance-testing\results\results.jtl" -e -o "D:\jmeter-performance-testing\reports\html-report"
```

**Command Options:**

| Option | Description |
|---|---|
| `-n` | Runs JMeter in non-GUI mode |
| `-t` | Specifies the JMeter test plan |
| `-l` | Saves test results in JTL format |
| `-e` | Generates the HTML dashboard |
| `-o` | Specifies the HTML report output directory |

**Note:** Ensure the results file can be overwritten and the HTML report output directory is empty or does not exist before executing a new test. Also ensure the CSV path in the test plan is valid on your machine.

### C. Viewing the HTML Report

After successful execution, open:

```text
reports/html-report/index.html
```

The HTML dashboard provides a detailed overview of the performance test execution.

## 9. Performance Test Results

The following results were recorded during the non-GUI execution:

| Performance Metric | Recorded Result |
|---|---:|
| Total Samples | 100 |
| Average Response Time | 486 ms |
| Minimum Response Time | 220 ms |
| Maximum Response Time | 2605 ms |
| Throughput | 4.2 requests/sec |
| Error Count | 0 |
| Error Percentage | 0.00% |
| Test Duration | 24 seconds |

### Results Analysis

- A total of 100 HTTP requests were executed.
- The test completed with a 0% error rate.
- The average response time was 486 milliseconds.
- The minimum response time was 220 milliseconds.
- The maximum response time was 2605 milliseconds.
- The observed throughput was approximately 4.2 requests per second.

The test completed successfully without any reported failed samples.

These results represent a small demonstration load test and should not be considered a production capacity benchmark.

## 10. HTML Performance Report

The generated JMeter HTML dashboard provides:

- Request statistics
- Average response time
- Minimum and maximum response times
- Response time percentiles
- Throughput analysis
- Error percentage
- Performance graphs

The generated report is available in:

`reports/html-report/`

Open `index.html` to view the dashboard.

## 11. Best Practices Followed

- Used a dedicated test plan structure.
- Parameterized booking IDs using CSV Data Set Config.
- Implemented HTTP and JSON assertions.
- Used a Constant Timer to introduce delays between requests.
- Kept the load limited to 10 virtual users.
- Executed tests using JMeter non-GUI mode.
- Generated JTL results and HTML performance reports.

## 12. Disclaimer

This project uses the Restful Booker public demo API for learning and testing purposes.

A limited load of 10 virtual users was used to demonstrate performance testing practices without generating excessive traffic.

---

**Author:** Sameer Sattar

**Project:** QA Engineer Assignment – Part 3: Performance Testing

**GitHub Repository:** https://github.com/sameersattar123/jmeter-performance-testing