_**The goal of the Automation Strategy is to define a strategy that provides the most value for our Automation Investment. Each product team will have its own unique method of approaching the automation strategy because the product behavior determines how the automation strategy will be established. What you will see below is a form of automation strategy that I have established and followed.**_

_**Automation is not an option, but a mandatory means of establishing coverage across the product.**_

## Problem Statements and the Approach
* How do we differentiate what to test between API and UI Testing for a feature?
  * UI: Focus on UI behavior and the elements on the page.
  * API: Focus on business logic and data validation.

* What is the level of testing required to effectively validate expected behaviors of a feature via Automation?
  * UI: We want to keep the level of testing enough to efficiently and effectively create a workflow to validate all the available UI behavior and the elements on the page.
  * API: We want to keep the level of testing to full functional verification, where we are validating the business logic behavior and validating the
data.

* What is the recommended approach to test the Product features via API/UI Automation?
  * See guidelines below

As discussed in the test strategy here is a look at the test Prymid again:
![image](https://github.com/jaisannaidu/qedocs/assets/52753342/736249cd-7395-4ce6-8a48-dc7503a1e207)

## Guidelines for UI Automation
### Do's
1. The UI Automation framework will be based on the Page Object Model, also known as POM.
    1. POM is a design pattern that creates an object repository for storing all web elements/functions. It helps reduce code duplication and improves test case maintenance.
1. Work with the designer and UI developer to understand how the UI flows and how it is being integrated with the API.
    1. Ensure 100% API test coverage has been established.
    1. Study the UI Mockups and validate that it does not have any flaws.
1. Work with the developer to understand what may cause UI failures.
    1. Third-party upgrade impact.
    1. Common component change.
    1. UI dependencies and their impact.
        1. e.g. Changes in Tasks impacting Status Report.
    1. Browser sensitivity.
1. Understand the difference between data setup and test objective.
    1. Utilize an existing dataset or direct API injection to create data
1. Design the test script for the feature
    1. Add reusable methods/selectors in the .po files
    1. Ensure every "it" block is a valid design step with proper assertions
    1. Every action must be followed by an expected statement or expected condition, when necessary.
    1. Automate capabilities to cover every UI element and its behavior to maximize UI automation testing.
    1. Ensure that each function is simple and small in size for maintainability.
    1. Distinguish between smoke/sanity and functional UI tests.
        1. e.g. blueprint.modules.smoke.spec.js / TCID:65401 - Blueprints - Administration - Modules - Modules CRUD Operations
    1. If the product is based on security permissions, then automate UI impact by Role based security privileges
        1. e.g. Test the ability of a user who can edit and can not edit RM Grids.
        1. Test the ability of a user who can add team members and can not add team members to a Project.
    1. Design the test scripts in a manner in which they are simple, readable, debuggable, and maintainable.
    1. Always teardown and clean up after each script. The script should always be re-runnable, and work together with other scripts without collision.
    1. Revert the data back to its original state or delete the data created within the script in the teardown section of the script.
    1. Always refer to the automation framework documentation for best practices.
1. Look for opportunities to enhance existing scripts instead of writing new ones for feature enhancements.

### Don'ts
1. Avoid automating time-consuming data setup or data that can be quickly generated via API setup.
1. Avoid test automation redundancy for common UI components.
    1. You may need to talk to UI Architects, Developers, and cross-team members if you do not understand the test coverage for these components.
    1. Confirm and understand what are the common UI components that are being reused across the application.
1. Avoid the use of browser.wait().
1. Avoid automating functional end-to-end integration Flows using UI framework.
    1. Such as lengthy persona-based E2E.
    1. These can be done using API tests or broken into smaller UI tests.
    1. The longer the test the harder it is to maintain and debug failures.
1. Avoid adding test IDs for every UI element.
    1. Only add test IDS when required for the UI element.
1. Avoid bulking up the UI automation suite. 
    1. It is a maintenance hazard.
    1. It can take a long time to finish executing.
    1. Tests need to be fast. Since the whole goal for automation is fast feedback.
    1. Avoid automating every single test permutation. Only select the most impactful and wide coverage areas of the component.
    1. Avoid duplication.
1. Do not write a test that is not re-runable.

## Guidelines for API Automation
### Do's
1. Work with the developer to understand how the UI is being integrated with the API.
    1. Understand the API test coverage for the microservice layers.
1. Automate all supported/unsupported VERBS for private/public APIs.
    1. Automate all the supported fields and their constraints (Required, Unique, Size, datatype mismatch)
    1. HTTP verbs: There are 5 basic request patterns that apply to most endpoints, and these are based on the HTTP verbs. The basic request patterns are: 
        1. Retrieve a single item (GET)
        1. Retrieve a list of items (GET)
        1. Create an item (POST)
        1. Update an item (PUT)
        1. Delete an item (DELETE)
1. Automate all business rules and error validations.
    1. e.g. Task Finish Date impact to Project Finish Date.
1. Automate Data Validations.
    1. e.g. Filter permutations and combinations for private API's like ResourceAllocation and Investment Allocations.
1. Automate all authentication/authorization behaviors.
    1. e.g. Use users with - global, instance, and OBS rights to test authorization behaviors.
1. Automate Integration flows.
    1. e.g. Blueprint Administration impact on ProjectTiles.
1. Look for opportunities to enhance existing scripts instead of writing new ones for feature enhancements.

### Don'ts
1. Avoid the use of time-consuming data injection wherever applicable
    1. Use a smaller size data setup to speed up tests.
1. Avoid creating large tests that require a lot of data setup and teardown of that data.
1. Do not automate all operators and complex filter conditions.
1. Avoid limiting the test scripts to the use of only an admin user.
    1. It's important to simulate real-life user permission scenarios.
1. Do not write a test that is not re-runable.





        

























