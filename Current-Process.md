# Current Process Description
This section contains a description of the team's current process.

## Ticket states
The current process defines the following ticket states for feature and bug work:

| Ticket State      | Description                                                                                                    |
|-------------------|----------------------------------------------------------------------------------------------------------------|
| TODO / Planned    | Distinguishes tickets from the general backlog to indicate that the team intends to work this ticket now/soon. |
| In Progress       | Developer has begun work on the ticket.                                                                        |
| Blocked / Waiting | Issue encountered that prevents work to continue while awaiting a resolution.                                  |
| In Review         | Development complete, and team is evaluating the completed work.                                               |
| In Test           | Review complete, and awaiting (or undergoing) release testing.                                                 |
| Done              | Release test complete, and feature is deployed to "prod" environment.                                          |


# Ticket state transitions
All possible tate transitions, along with the conditions that are required to transition from one state to another, are
listed in the following table:

| From State        | To State          | Condition                                                                                          |
|-------------------|-------------------|----------------------------------------------------------------------------------------------------|
| TODO / Planned    | In Progress       | Developer self-assigns ticket, creates ticket branch, and begins work.                             |
| In Progress       | Blocked / Waiting | Blocking issue(s) encountered, awaiting resolution.                                                |
| Blocked / Waiting | In Progress       | Issue(s) resolved, resuming work.                                                                  |
| In Progress       | In Review         | Work finished, branch artifacts deployed to ticket branch test environment, merge request created. |
| In Review         | In Test           | Reviewers determined that submitted work meets definition of done criteria.                        |
| In Test           | Done              | Release testing passed, and changes are deployed to "production" environment.                      |

# Ticket flow description
In general, most tickets follow this process:

1. Developer moves ticket from "TODO/Planned" to "In Progress".  Self-assigns ticket if assignee is not the developer.
2. Create ticket branch to implement resolution.
3. If blocking issues are encountered, move ticket to "Blocked / Waiting" until resolution allows work to continue.
   - When resolved, move ticket back to "In Progress".
4. When work is finished, deploy artifacts built from feature branch to a test environment and move ticket to "IN REVIEW".
   - Create merge request
   - Include instructions to evaluate the submitted work
   - Include deployment location/url or how to access changes for evaluation
   - Assign reviewers
5. Reviewers review the changes against "definition of done" criteria.
   - make suggestions
   - functionally test changes using provided procedures
6. Developer merges changes into main and closes the merge request.
7. Developer moves ticket to "IN TEST"
8. When the team decides to release, a release branch is cut with all changes in "main" branch.
9. Release branch built and deployed to "integration" environment.
10. With "integration" deployment as the target, tickets "IN TEST" are functionally tested again
    - Tickets that pass testing are closed and the state is changed to "Done"
    - Tickets that fail testing have issues opened against the development ticket
11. After all tickets pass testing, released artifacts are built and deployed to "production" environment.

# Definition of done
The definition of done for this process means that:

* All changes have been made.
* All changes have been tested by automation when applicable.
* All changes have been reviewed and approved by development team.
* All changes have been functionally tested by development team.
* All changes have been functionally tested in "integration" environment.
* All changes have been non-functionally tested (e.g. performance) in an integration environment
* All changes have been deployed to "production" environment.
