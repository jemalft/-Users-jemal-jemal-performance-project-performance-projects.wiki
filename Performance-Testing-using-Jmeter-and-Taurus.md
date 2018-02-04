In this initial phase of performance testing assignment, I have done a bit of research to choose Taurus as performance testing tool of my choice since, Taurus has a good test result reporting capabilities, easy to Integrate into continuous integration pipeline, simplicity, and can run with existed functional or non functional testing Frameworks like Selenium and Gatling.

Taurus test can easily be set up by converting JMeter performance test plan in the YAML file script. The actual test can be executed in the command line or NON-GUI mode.For detail, steps to set up and readings refer https://github.com/jemalft/-Users-jemal-jemal-performance-project-performance-projects

In this sample load testing exercise, I will try to analyze test results and identify the bottlenecks where concurrent users would be failed to upload 10mb of CSV file where an abrupt increase in average response time and latency.

