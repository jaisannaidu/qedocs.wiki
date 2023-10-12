## Overview
**_Writing test cases is an important skill for quality assurance professionals, as it helps them verify the functionality and reliability of software applications. There are different types of test cases, such as the list below, that serve different purposes in testing._** 
1. functional (UI/API), 
1. non-functional, 
1. performance, 
1. security, 
1. accessibility, 
1. usability,
1. upgrade,
1. data validation,
1. ethical/non-ethical
1. conversational,
1. unit, 
1. integration,
> 

## Best Practices for Writing Manual Test Cases:

1. Use a clear and consistent format for test cases, such as a template or a spreadsheet, or a test case repository tool such as HPALM or TFS, that includes fields like test case ID, title, description, steps, expected results, actual results, and status.

1. Write test cases that are simple, transparent, and assertive. The title of each test case should be short and descriptive. The steps should be broken into the smallest possible segments to avoid confusion. The expected results should be precise and verifiable.

1. Focus on the end-user requirements and the user journey when writing test cases. Map test cases to reflect every aspect of the software functionality and user experience. Use the specifications document and the requirements document to do so.

1. Avoid repetition and redundancy in test cases. Use test case management tools or frameworks to reuse or parameterize test cases. Eliminate any unnecessary or outdated test cases that do not add value to the testing process.

1. Review and update test cases regularly to ensure they are relevant and accurate. Involve other stakeholders, such as developers, business analysts, and customers, in the review process to get feedback and suggestions. Incorporate any changes or enhancements in the software into the test cases.
>

## Process of Ideating, Writing, Collaborating, Reviewing, and Finalizing test cases for Automation

_**The above steps can be created for manual testing, but it's a time-consuming process. As it requires you to write detailed steps. Below I will try to simplify the process so that it can be used for both manual executions, but also the end goal of automating the test cases immediately after the feature is stable enough.**_

1. Work with your product owner to clearly understand the requirements and especially focus on the acceptance criteria that define the functional behavior of each capability. Each functional behavior can be broken down into multiple test cases.

1. As you are analyzing each functional behavior you may have additional questions that arise from the requirements that are not clearly defined. Such as what will be the impact of this new capability with the existing capabilities. Or if the client did something particular what would be the outcome of it? Therefore, it's important to start documenting all of your questions directly into the story or implement a spreadsheet that contains this info.

1. I would suggest the following column headings: | Detailed Behavior | Expected Result | Questions |.
    1. In the Detailed Behavior section write the exact functional behavior, followed by the expected result of those actions. If you have any confusion or questions about those actions, write them all down in the questions section. 
    1. It's critical that you self-brainstorm these expected results and understand how the client will utilize these capabilities together to solve their problems. Go back and analyze these questions as it may bring up additional questions or you can further clarify them.

1. Another important step in this process is to bring in other quality engineers to perform the same exercise in a collaborative manner. 
    1. The approach is for the QE Lead to present the requirements of each story quickly and then request each QE to write down what types of test cases should be generated. This can be a quick meeting or a Teams discussion thread/Chat.
    1. Each QE will document all of these Test Cases in the spreadsheet.
    1. The initial test cases can be high-level so that it doesn't take too much time. Which means no need to add any steps at all.
    1. The reason for having each QE engineer work alone is that each person thinks differently and their creativity is enhanced when working alone, and not interrupted or disturbed by others' ideas.
    1. Remember you are the voice of the client, therefore always think how the client will use the product.
    1. Think of both positive and negative approaches.
    1. What are those corner cases and what is the likelihood of a client stumbling into them?
    1. It's important to keep a boundary and not go overboard with use-cases. As some of these will become useless.

1. The QE Lead will then schedule a meeting with all the QEs to review each individual contribution of test cases. 
    1. Remove all duplicate test cases and combine them all into a single spreadsheet including all the questions.

1. The QE Lead will then meet with all the stakeholders such as the Product Owner, Software Engineer, UI/UX Designers, and other QEs to review the test cases and go over all the questions.
    1. To save time, you can upload the spreadsheet into a Teams Chat thread or share the document. 
    1. Ask the stakeholders to quickly answer the questions and confirm if the test cases are correct and if we are going on the right path. You can set a time limit as to when this needs to be completed.
    1. Once these are reviewed and questions answered you can either move forward or set up an actual meeting to further clarify, as some of the answers may cause further confusion.

1. Once the requirements and functional behaviors are understood, you can continue fine-tuning the high-level test cases. These can be documented in a spreadsheet and then uploaded into each story.
    1. Keep in mind that all of these test cases need to be fully automated
    1. Separate out automatable and non-automatable test cases. As well as functional and non-functional test cases.
    1. Only select the most impactful test cases. You don't want to automate every single test case or document them.
    1. Write test cases that combine all the smaller functional actions together.
    1. This way when you automate you can create smaller functions and then combine those smaller functions together to create end-to-end integrated flows.
    1. Smaller functions will allow you to debug faster and maintaining them will be a lot easier.
    1. This is why the page object model is the way to go for easier maintenance of your functions and test cases.

1. The final step would be to provide these test cases as part of the test plan and have it reviewed by the team.
    1. Pay attention to the feedback and never get defensive, but explain why you have selected such an approach.
    1. Change anything that makes sense.
    
1. Be ready to fine-tune these test cases as soon as you start exploratory testing.
    1. Use the list of test cases as your checklist, when manually verifying each capability.
    1. This is where you will see the actual behavior and where you fine-tune the test cases and make them ready for automation.
>

_**These are some of the tips that can help you write effective test cases that can identify and report any errors or issues in the software applications.**_