_**Following is an example of what to input for specific fields with a defect(bug) based on JIRA. Most of these fields are common across all the defect tracking systems.**_

## Defect Field Definition & Purpose
1. **Summary** 
    1. A short and accurate summary of the defect failure.
    1. Be precise and specific. Include the exact nature of the failure without too many or too few details or vague statements. Try to summarize the problem in minimum words, yet in an effective way. Keep in mind that this is the title text that will appear in all bug report searches by various stakeholders.
    1. In the Summary section of the bug, enter the Title of the Page where the bug was found. By doing this, a person can search on these terms and reduce the number of hits they get back. Example: Project Page - Scenario menu vanishes on clicking on the new scenario button.
1. **Priority**
    1. Priority rates the urgency and importance of fixing the bug, relative to the stated project goals and priorities.
    1. Values will range from P0, P1, P2, P3, P4 and etc. P0 is a stop-ship defect or an error that renders a Product inoperative or causes such Product to fail catastrophically and requires immediate attention.
1. **Severity**
    1. Severity rates the impact of a bug on the perceived quality of the product. Therefore, it's important to be clear how the severity of bugs is assigned.
    1. Values will range from S0, S1, S2, S3, S4 and etc. S0 affects critical data or functionality and leaves users with no workaround.
1. **Component(s)**
    1. Product component where the bug is found.
1. **Affected Version(s)**
    1. Original release in which the bug was introduced and/or the release you found the bug.
1. **Fix Version(s)**
    1. Do not select any value until your Team triages the bug.
    1. This field will be used by development engineers to either schedule a fix for the bug while it is in unresolved status or mark versions
the bug has been fixed after it has been resolved.
1. **Reporter**
    1. Auto-populated with logged-on user's name.
1. **Description** 
    1. Detailed description of the failure.
    1. Describe in detail the failure and any additional information (e.g. configurations and settings, specific data set where the failure occurs, etc.) that may help development engineers to sufficiently reproduce the failure in addition to steps to reproduce documented separately. Be thorough but not too lengthy. Confine your description to clear statements of facts. State the impact of the bug and its ramifications (if any) which can justify the bug's severity and priority. If the failure was found when executing an automated script, include the automation script's name/id in this field.
1. **Technical Details**
    1. Copy error logs or traces or other technical information into this field.
    1. GIF or movie file that articulates the STRs
    1. Screenshots that show the error message or the defect.
1. **Steps to Reproduce (STR)**
    1. Exact steps reproduce the failure.
    1. If the failure is sporadic in nature and not reproducible at will, list the exact steps taken when the failure was last reproduced.
1. **Expected Results**
    1. The expected correct result/behavior instead of the failure.
    1. Write a precise summary of how the application should have behaved if the failure was not present.
1. **Actual Result**
    1. The failure that you are reporting.
    1. Summarize the first symptom of a failure that you have noticed. Do not include subsequent failures in this field. Those may be occurring due to the first failure. Any subsequent error behaviors can be noted in the 'Description' field.
1. **Workaround**
    1. Alternate paths to successfully completing the action while avoiding failure.
    1. If more than one workaround exists, list all of them in this field. If no workarounds are found, leave this field blank.
1. **Assignee**
   1. This field should be left blank for the Development Lead or the Manager to assign bugs for fixing. Select an assignee only if you have been working with a development engineer to resolve the failure and have asked you to assign the bug to him/her.
   1. If not known, assign to the Scrum Master when logging the bug; when triaged, re-assign the bug to the Development Engineer to resolve the failure.
1. **QA Assignee**
   1. QA Engineer to verify the fix after the bug is resolved.
   1. This field should be left blank for the QA Lead / Manager to assign bugs for verification. Select yourself as a QA assignee, if you are working with the development engineer to resolve the failure and expecting a fix in the short term.
1. **Build Found**
   1. Build number where the failure was found.
   1. Always keep version and build numbers at your fingertips when testing for accurate and efficient bug reporting.
1. **Test Cases**
   1. ID and name of the test case or test script where the failure was found while executing it.
   1. Ensure to include the bug number on the Test Case or Test Script executing where the failure was found. If the failure was found
during exploratory testing, and the use case or scenario does not have a corresponding test case or script, mark it as N/A and communicate this gap to your QA lead.
1. **Root Cause**
   1. Root cause will be determined by the development engineer resolving the issue who should populate this field. If you are aware of the probable root cause of the failure, make a note of it in the 'Description' field.
1. **Impact Analysis**
   1. This field will be populated by the Feature Dev. The engineer who will fix the bug. Information in this field shall be used by Feature QA Engineers during the bug verification process.
1. **QA Validation Closing Comments Template**
   1. Please use the following template example for all QA defect closures.
       1. QA Bug Validation Closing Comments:
           1. Test Server:
           1. Build Used:
           1. Browsers Used:
       1. Validation Comments:
           1. Validated STRs
           1. GAP Coverage: Add a Test Case and automate it if possible.
           1. End Results: Pass or Fail
1. **Developer Template before checking in change set - add this as a Comment on the bug**
    1. PR URL:
    1. Rationale: 
       1. Description of why you made the change the way you did; explain your approach.
    1. Files affected:
       1. List of files you changed
    1. Tests:
       1. Describe what you did to test your fix
    1. Functional Impact:
       1. Provide testing suggestions




















