## Scope and Overview
### The purpose of this document is to provide an overall test strategy.
* The test strategy should spell out why and how each of the many components will be tested in the overall infrastructure.
* The end goal of our strategy is to perform:
  * Frequent end-to-end automated regressions to determine the health of overall production environments.
  * Create a suite of end-to-end regression testing to ensure product quality before and after code deployment.
  * Establish continuous regression testing with our end-to-end automation suite on every build.
  * Sanity-level automated tests to be part of CI/CD to be executed every check-in.
  * Continuous performance monitoring via K6 to be executed as part of CI/CD for every check-in.
  * SonarCube Code Coverage to be 80% or higher
  * Establish continuous security testing as part of CI/CD. CST consists of software composition analysis (SCA) and static application security testing (SAST). SCA checks which libraries your application uses and looks for vulnerabilities in their repositories.



