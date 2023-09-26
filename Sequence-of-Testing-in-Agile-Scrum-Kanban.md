**_These are the steps that I established and followed to ensure that quality engineering team members adhere to the Quality Agile process and order of execution. These steps can be changed based on what the team wants to follow as per their Agile charter._**

## Sequence of Testing

1. Collaborate with PO/UI/UX Designers on the feature UI Mock-ups and vent out any gaps. 
    1. Provide as much product detailed information to the designers and PO so that they are able to make the relevant decisions. 
    1. Information such as functional behavior and technical details on the front-end and back-end.
    1. Or ideate on new behavior and confirm how it may impact the existing features.
    1. The main idea behind this early meeting with the designers and PO is to ask all the important feature behavioral questions by the SQE.
    1. Help the PO break down features into reasonable stories.
1. Collaborate with PO and determine the scope of testing and go over acceptance criteria laid out in each testable story.
    1. Document high-level test scenarios based on the acceptance criteria within the stories.
    1. These high-level test scenarios will be broken down further into testable units that will be fully automated by the Quality team.
    1. It can also be used to understand the scope of testing and what the behavior of the features will be.
1. Discuss and ensure that SE, PO, and SQE are all on the same page as far as what will be implemented and what will be tested.
1. Create a Test Plan and review it with the relevant stakeholders (SQE, SE, POs, Designers)
    1. Discuss and collaborate with the SE on what and how the stories will be tested.
    1. Ensure that SE understands all the test scenarios that will be executed.
    1. Set a deployment schedule with the SE for when the code will be pushed to test servers or when it will be available for a local build.
1. Before receiving the implemented features for testing, ensure that the SE has done their due diligence of performing basic tests for obvious 
errors, failures, and broken functionality.
    1. SQE should have provided a list of manual tests for the SE to execute before handing it over to the Quality Team.
    1. These tests basically validate all the acceptance criteria laid out in the stories.
    1. Go through all the code blocks with SE and get an explanation of how the code functions.
    1. Review their unit and integration tests to understand how it's written and how they are verifying their code.
1. Before starting any tests against the test environments ensure that
    1. The test environment is updated with the latest code for all the different dependencies and integrations.
    1. Both the front-up and back-end code should be the latest.
    1. All the browsers have been updated to the latest version of desktop and mobile.
    1. Collaborate with SE and ensure that they are checking in stable code daily.
    1. To ensure that SE is checking in stable code, they will need to have unit tests passing 100% for all new and existing code that gets delivered.
    1. They can also utilize any available E2E automation tests to verify their code locally.
    1. If existing automation scripts will be impacted by the latest code, then either the SQE or SE will need to make changes to the 
script before the feature code is checked in.
        1. This is to ensure that automation scripts will not fail.
1. It's all about fast feedback at this point, therefore follow the happy path and execute all the high-level tests manually by doing a bit of exploratory testing.
    1. Document all the new tests that are exposed during this process for automation later.
    1. Log all the defects that are found during this process and alert the SEs.
    1. Ensure that SQE/SE/PO understands the defect logging process.
1. Verify and close defects as they are fixed and delivered to Dev-Branch or Test Environments.
    1. If there are any changes that affect the design or the UI flow, then PO/Designers need to be consulted first before making those changes.
1. Ensure that the entire stack is being tested, such as
    1. Navigating across menus and pages.
    1. Filling out forms and submitting them.
    1. Verifying the DB for these submitted data points or wherever the data lives.
    1. Ensure that error logs are generated for any UI failures.
    1. Monitor UI performance and degradation as more fixes are pushed into the build.
    1. Execute a sub-set of security-related tests
1. Continue testing and logging defects
    1. Keep consistent fast feedback communication with the SE and PO.
    1. Continue to review defects and design/usability recommendations with SE, PO, and Designers.
        1. Created defects and stories/tasks for agreed recommendation defects and design changes.
1. Once the features are stable enough start UI and API Automation
1. Review all automation test scripts with SE and PO to ensure that:
    1. Correct use cases are being automated.
    1. The flow of the tests is accurate.
    1. Overall test coverage is established.
1. Once automation scripts are stable and fully implemented, check it in.
    1. All scripts should be part of daily continuous regression testing (CRT)
    1. Integrated with CI/CD Pipeline (e.g. CircleCI).
    1. Reports should be generated and sent to the team daily.
1. A comprehensive testing report should be published on a daily basis that includes the following
    1. List of total tests. Both manual and automated.
         1. List of total tests that are failing and passing.
         1. How long until we are done with remaining test executions
    1. Total number of defects logged
         1. Defects that are: open, re-opened, fixed, pending validation, validated, and closed.
    1. Performance metrics.
    1. Security test results.
    1. Localization test results.
    1. Any number of data points can be added for tracking, depending on what is important to the team and leadership.
    1. Based on the number of defects the SQE may need to set up daily defect scrubbing meetings with the PO/PM/Designers/SEs.
1. The daily routine for SQE will be to monitor all automation script executions via test reports.
    1. If the tests are failing, then SQE or any member of the team should immediately investigate the failure.
    1. If the failure is a product defect, then log it and ensure that the Team knows about it.
    1. If it's a script failure, then determine what changed in the code and fix it & check it in
1. The story or the feature is complete when the following items are fully implemented:
    1. Acceptance criteria have been met for all stories or exceptions have been made and documented.
       1. Exceptions are features that have been either deemed not MVPs or have been removed from the initial scope.
       1. Stories have been created and moved out of the current Release.
    1. All unit, integration, and E2E automation have been implemented and integrated into CI/CD pipeline for Continous Regression Testing (CRT).
    1. All defects have been:
       1. Fixed
       1. Delivered
       1. Verified
       1. Closed
    1. Exploratory testing (XT) has been conducted for Business & Team Acceptance
       1. SQE will coordinate and host the XT Testing.
       1. Any design recommendations during XT have been reviewed by PO and stories/tasks created.
       1. Any new changes should be implemented and have to go through the cycle.
       1. All defects should be logged by the team members who found them after reviewing them with PO/SQE/SE.
    1. Review the final design with the UI/UX Designer for final approval.
       1. PO/SE/SQE should be part of this discussion.
    1. SQE signs off on the features and publishes the QASO Document.
    1. PO acceptances the features.
1. Ensure that all tracking items have been marked "done" in TFS, such as:
    1. Analysis/Spikes
    1. Defects
    1. Tasks
    1. Stories
    1. Features
    1. Time has been inputted
1. All feature documentation has been reviewed and published.
1. Deployment plan to production has been reviewed and published.
1. Deploy the features to production
    1. SQE to lead the post-production validations
1. Monitor the error logs and any feedback from clients
    1. Quickly mobilize key team members to fix any issues that arise after post-production




   
