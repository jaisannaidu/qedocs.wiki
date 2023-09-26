**_These are the steps that I established and followed to ensure that quality engineering team members adhere to the Quality Agile process and order of execution. These steps can be changed based on what the team wants to follow as per their Agile charter._**

## Sequence of Testing

1. Collaborate with PO/UI/UX Designers on the feature UI Mock-ups and vent out any gaps. 
    1. Provide as much information to the designers and PO so that they are able to make the relevant decisions. 
    1. Information such as functional behavior on the front-end and back-end.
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
1. Before starting any tests against the test environments ensure that:
    1. the test environment is updated to date with all the different dependencies and integrations
    1. Both the front-up and back-end code should be the latest
    1. All the browsers have been updated to the latest version of desktop and mobile
    1. Collaborate with SE and ensure that they are checking in stable code daily.
    1. To ensure that SE is checking in stable code, they will need to have unit tests passing 100% for all new code that gets delivered.
    1. They can also utilize any available E2E automation tests to verify their code locally.
    1. If existing automation scripts will be impacted by the latest code, then either the SQE or SE will need to make changes to the 
script before the feature code is checked in.
        1. This is to ensure that automation scripts will not fail.
