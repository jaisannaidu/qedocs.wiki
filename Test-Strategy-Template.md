## Scope and Overview
_**The purpose of this document is to provide an overall test strategy.**_
* The test strategy should spell out why and how each of the many components will be tested in the overall infrastructure.
* The end goal of our strategy is to perform:
  * Frequent end-to-end automated regressions to determine the health of overall production environments.
  * Create a suite of end-to-end regression testing to ensure product quality before and after code deployment.
  * Establish continuous regression testing with our end-to-end automation suite on every build.
  * Sanity-level automated tests to be part of CI/CD to be executed every check-in.
  * Continuous performance monitoring via K6 to be executed as part of CI/CD for every check-in.
  * SonarCube Code Coverage to be 80% or higher
  * Establish continuous security testing as part of CI/CD. CST consists of software composition analysis (SCA) and static application security testing (SAST). SCA checks which libraries your application uses and looks for vulnerabilities in their repositories.

### Simplified SDLC Team Goals & Best Practices
* All PRs go through unit/integration level testing via CI/CD once it's checked in and before it's merged to master.
* Code can not be merged into the master branch if tests are failing in the dev branch.
* Unit/Integration tests need to be 100% passing before a build is generated
  * The latest version of the code is built. 
  * This version is then deployed to the team's testing environment. 
  * All automated regression end-to-end, performance, and security tests are then executed against this testing environment. 
    * Once the tests are completed successfully, an email or a cloud dashboard report summarizing the test results is sent to the team.
    * If tests are failing it is the team's daily priority to investigate immediately and fix the defects or fix the failing scripts.
* Feature code check-ins to "Master" should be frozen until tests pass 100% again.
  * Only defect fixes should be checked in to fix the broken build.
* This is a continuous cycle that repeats itself from the top.
  * In order to maintain a continuous cycle engineers who contribute code to the dev branch are encouraged to run fully automated regressions locally before checking in their code or perform manual verifications if the fix is minor.
    * They can always generate a branch and let the QEs responsible for the fix or the feature pull the branch locally and run automated/manual verification.
    * This practice will ensure that no disruptions are introduced due to failing tests or broken builds.
  * If tests are broken due to assertion mismatch or change, then the QE or the Engineer should take responsibility for fixing the broken test and push it as part of their overall code push

## SDLC Testing Approach
_**Tests create a feedback loop that informs the developer whether the product is working or not. The ideal feedback loop has several properties**_
* It's fast
  * No developer wants to wait hours or days to find out if their change works.
  * Sometimes the change does not work - nobody is perfect - and the feedback loop needs to run multiple times.
  * A faster feedback loop leads to faster fixes.
  * If the loop is fast enough, developers may even run tests before checking in a change.

* It's reliable
  * No developer wants to spend hours debugging a test, only to find out it was a flaky test. 
  * Flaky tests reduce the developer's trust in the test, and as a result, flaky tests are often ignored, even when they find real product issues.

* It isolates failures
  * To fix a bug, developers need to find the specific lines of code causing the bug.
  * When a product contains millions of lines of codes, and the bug could be anywhere, it's like trying to find a needle in a haystack.

* Unit testing
  * As a team, we want to focus 70% of our testing via unit tests. Here is why:
    * Unit tests take a small piece of the product and test that piece in isolation. They tend to create that ideal feedback loop.
    * Unit tests are fast. We only need to build a small unit to test it, and the tests also tend to be rather small. In fact, one-tenth of a second is considered slow for unit tests.
    * Unit tests are reliable. Simple systems and small units in general tend to suffer much less from flakiness. Furthermore, best practices for unit testing, in particular, practices related to hermetic tests, will remove flakiness entirely.
      * A hermetic test is a test that is completely self-sufficient. It is fully independent, therefore every time a test is run, you are absolutely sure that a failure is a real failure and had nothing to do with a dependency going wrong.
    * Unit tests isolate failures. Even if a product contains millions of lines of code, if a unit test fails, you only need to search for that 
small unit under test to find the bug.

* Integration Testing
  * Unit tests do have one major disadvantage, even if the units work well in isolation, you do not know if they work well together. This is the reason we want to focus 20% of our testing via integration testing and this is why:
    * An integration test takes a small group of units, often two units, and tests their behavior as a whole, verifying that they coherently work together.
    * If two units do not integrate properly, why write an end-to-end test when you can write a much smaller, more focused integration test that will detect the same bug? 
    * While you do need to think larger, you only need to think a little larger to verify that units work together.

* End-to-End(E2E) Testing
  * Even with both unit tests and integration tests, we will have a small number (10%) of end-to-end tests to verify the stack as a whole. To find the right balance between all three test types, the best visual aid to use is the testing pyramid below.
    * End-to-end testing is a Software testing methodology to test an application flow from start to end.
    * The purpose of End-to-end testing is to simulate the real user scenario and validate the system under test and its components for integration and data integrity.
    * It is performed from start to finish under real-world scenarios like communication of the application with hardware, network, database, and other applications.
    * The main reason for carrying out this testing is to determine various dependencies of an application as well as ensuring that accurate information is communicated between various system components. 
    * It is usually performed after the completion of functional and system testing of any application.
    * ![image](https://github.com/jaisannaidu/qedocs/assets/52753342/eb6bd002-9b33-47d2-ab94-4818520c5de5)

## Highlevel Agile SDLC Testing Break-Down Steps
_**These steps are specifically designed for Agile Scrum or Kanban.**_

_SE = Software Engineer | SQE = Software Quality Engineer | PO = Product Owner | PM = Product Manager | PJM = Project Manager_

1. UI/UX/SE/SQE/PO to collaborate on high-fidelity mockups and validate the design of the new feature
    1. This is to ensure that if there are gaps that are identified, then POs are there to add additional scope and refine the mockups before they get into iteration planning.
    1. This is the core team that has the most experience in existing products and is able to understand the design aspect of the product.
    1. SQE is there to provide their functional expertise of existing features and ask all the relevant questions to vent out the UI design with the designer. They are also there to validate any technical requirements for any new scope that gets added with the SE and PO.
    1. SQE also documents all the high-level test scenarios by collaborating with the team. 
    1. This will provide concrete examples of end-to-end flows that the business wants and validate the design and acceptance criteria created by the Designers and PO.
1. SE will implement & execute Unit and Integration tests as part of feature implementation
1. SE will also perform basic tests manually to detect obvious issues & defects via POSTMAN or UI (or any other tools) against their local build
1. SQE will perform exploratory manual tests to verify for obvious defects using identified use cases provided by PO.
    1. If additional tests are identified, then those will be added to the regression suite
1. SQE will verify all acceptance criteria for the feature have been met as described in the Story.
    1. If additional functional behavior(s) are identified, then SE/SQE/PO are to meet and discuss those to ensure that scope creep did not occur.
1. SQE will perform full stack automation tests using API/UI Automation Tools.
1. SQE will also perform all non-automated manual tests as part of full integration testing.
1. SQE will perform security, performance, localization, accessibility, and any other integration tests that require a specific setup or test environment.
1. SQE will verify UI tests against all supported latest browsers, mobile devices, and in different resolutions.
1. SE will fix all defects deemed high priority/severity by PO or SQE.
    1. When the defect threshold goes above 10 or more, SQE is to set up a meeting with the PO, SE, and PM to review and prioritize them. 
1. SQE will validate all defects and close them out in TFS/JIRA.
    1. Unless the defect is not fixed or partially fixed, then SQE will re-open the defect and inform the SE.
1. SE/SQE will ensure that all unit, integration & E2E automation tests are passing 100%.
1. UI/UX/PO/SE/SQE should review the final UI design, usability, and features implemented for the feature complete.
    1. If there are UI/Functional discrepancies, then additional decisions are to be made by the designers/PO.
1. SQE will set up exploratory testing for the team, business partners, and all interested stakeholders for acceptance of all major features.
    1. Any defects that are found during this session will be reviewed by the SQE and PO.
1. SQE QA signs off on feature testing by publishing the QASO Document.
1. PO accepts feature complete.
1. PM signs off on the feature complete.
1. PJM communicates feature complete sign-off to all stakeholders

