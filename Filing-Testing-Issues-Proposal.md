# Filing Issues Found During Testing / QA Proposal
This section contains guidelines for filing issue tickets for unexpected or incorrect behavior that is found during the
testing of our software.  Issue filing is very specific, and it should follow a uniform format, and it should serve a
very particular purpose.  Ensuring this consistency will streamline the triage process and result in predictable action.
Good ideas should be captured, but avoid using the QA process to create new requirements, define technical tasks, or to
introduce new user stories.  Instead, make a note of ideas that testing might generate.

## Issue content
When reporting an issue, it should consist of "just the facts".  Here is a list of the fields that an issue should
contain:

| Field                    | Description                                                                                                 |
|--------------------------|-------------------------------------------------------------------------------------------------------------|
| Title                    | A phrase or sentence that summarizes the issue                                                              |
| Environment              | Deployment name, hostname, browser, etc                                                                     |
| Expected Behavior        | The behavior that the test should have produced                                                             |
| Actual Behavior          | The behavior that was observed instead of the expected behavior                                             |
| Steps to Reproduce       | The specific procedure that will reproduce the unexpected behavior                                          |
| Visual Proof             | A screenshot, or other artifact that shows the unexpected behavior                                          |
| Description              | Other objective information that might aid in the triage and diagnosis of the issue                         |
| Link to Original Feature | If readily available, link to original feature for information about how the feature is intended to operate |
| Other Attachments        | Include other attachments, if available, like a console log                                                 |

## Triage and Prioritize
Issue tickets are triaged and, after disposition, bugs that the team accepts will be prioritized with the other backlog
work.

## Avoid assigning tickets
Just like user stories and other tasks, issues should not be directly assigned.  Developers will voluntarily select
high-priority bugs to work on, and assign the tickets to themselves.