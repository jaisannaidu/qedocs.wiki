# What is a Quality Sign-Off Document?

QASO Document is an official test document that declares the completion of testing. This declaration is recorded and referred to if required after the 
release. The test document will comprise of all test metrics, such as:

* List of all features & capabilities tested
* Total test cases executed
* Test cases pass & fail
* Test automation status
* Number of defects found, fixed, and deferred
* Any exceptions
* Enhancements logged
* Details of marquee features
* Step-by-step screenshots of the conversation workflow
* Team details

## What is the Entry Criteria for QASO?

* Features and defects fixed in scope and committed to release
* Test data reviewed, validated, and updated
* Test plan created, reviewed and finalized
* Test cases created, reviewed and finalized
* Test environment updated with the latest code/build
* Automation test scripts reviewed, validated and updated
* Automation test scripts are all green

## What is the Exit Criteria for QASO?

* Review of exit criteria for QASO
  * The team needs to agree and commit to what will be the exit criteria for QASO(feature complete)
* All features, capabilities, and defects met done done criteria
  * Met acceptance criteria validation
* Unit tests created and passing
* Feature PR reviewed and checked into test environment
* All feature-related code changes verified and finalized
* All feature-related code changes are finalized and deployed to test environment
* Defects fixed and validated
  * All P1/S1 & P2/S2 defects should be fixed and validated
  * All open P3/S3, P4/S4, & P5/S5 defects should be deferred to next release by the PO
* Test cases updated with new changes
* Test cases executed and all tests passing
* Automation scripts executed and all passing
* All feature-related stories and tasks have been reviewed for completion and closed out
* All technical documentation is finalized and uploaded to the release repo

## Whose responsible for QASO?

* The feature team(s) (all contributors)
  * The feature team has the responsibility to support and collaborate with the quality engineer(s) to meet the QASO entry and exit criteria
* Quality engineer(s) has the con on it
  * Ensuring that both entry and exit criteria have been met
  * If anything derails this process, then they are responsible for raising red flags
* Product owners are responsible for reviewing and validating the accuracy of the details within the QASO
  * Since they are responsible for each and every story it makes sense for them to ensure that the details match the outcome and the established acceptance criteria.
* Project managers are responsible for ensuring that the QASO document is completed on time
  * If there are any blockers Project managers are to collaborate with the teams to unblock them

##What happens after QASO?
* quality engineer creates a WIKI page with all the relevant info
  * Once created it should be reviewed and finalized by the team
* Quality engineer then sends out an e-mail or posts the QASO Document link to the stakeholders or to the extended teams
* POs/BAs/Management can use this link to broadcast the release of said features





