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

### Simplified Team SDLC Goals
* All PRs go through unit/integration level testing via CI/CD once it's checked in and before it's merged to master.
* Code can not be merged into master branch if tests are failing in dev branch.
* Unit/Integration tests need to be 100% passing before a build is generated
* The latest version of the code is built. 
* This version is then deployed to the team's testing environment. 
* All automated regression end-to-end, performance, and security tests are then executed against this testing environment. 
* Once the tests are completed successfully, an email or a cloud dashboard report summarizing the test results is sent to the team.
* If tests are failing it is team's daily priority to investigate immediately and fix the defects or fix the failing scripts.
* Feature code check-ins to "Master" should be frozen until tests are passing 100% again, unless it contains defect fixes.


