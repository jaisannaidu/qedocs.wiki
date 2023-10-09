## Purpose Statement
_**The purpose of this criteria is to give the go-ahead for full feature testing and regressions to the Quality Teams. All the criteria below need to be addressed in order to enter the code freeze phase. The code freeze timeline needs to be discussed during iteration planning. For example, QE may request that they need a week of testing, therefore feature completion needs to occur a day before that 1 week of testing starts. Timelines can be adjusted by QE as they evaluate the quality of the code.**_

1. All Stories are completed.
1. BA/PO have documented clear acceptance criteria in all stories.
1. SE/UX/PO have manually verified the acceptance criteria.
1. All happy path functionality has been tested and it's operational based on the acceptance criteria or the agreed UI/functional behavior.
1. Unit tests are completed.
1. All Code and production deployable artifacts have been reviewed.
1. All review comments will need to be addressed and checked in.
1. Code has been merged.
1. UI and API code will need to be merged if there are changes from other teams.
1. Code has been deployed to the test environment and it's functional.
1. All Tasks and Stories are marked done.
1. QE provides their testing timeline based on the new estimates if anything changed.
1. The team will need to adjust their deployment schedule based on these new timelines.
1. Grounds of Code Freeze to be lifted
    1. if the QE engineer finds
    1. several design flaws
    1. 10 or more defects within 30mins of testing
    1. missing acceptance criteria
    1. Quality team will stop testing and collaborate with the SE/UX to re-test and fix all of the functional issues before QE can continue testing.