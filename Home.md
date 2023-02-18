Welcome to the shits-and-giggles wiki!

[Current Process Description](link_page#link_section)
[Current Process Ticket Workflow Issues](link_page#link_section)
[Current Process Status Reporting Issues](link_page#link_section)

# Current Process

The current process has the following statuses for feature and bug work:

TODO, Planned, In Progress, Blocked / Waiting, In Review, In Test, Done.

In general, most tickets follow this process:

1. Move ticket from TODO/Planned to In Progress
2. Implement resolution in a branch.
3. Make changes available in test environment and move ticket to IN REVIEW. Assign reviewers
4. Reviewers review the changes made, make suggestions, functionally tests changes using provided procedures.
5. Developer merges changes into main and closes the merge request.
6. Developer moves ticket to "IN TEST"
7. At the end of the sprint, all tickets "IN TEST" are functionally tested again, and ticket is closed when testing passes.
8. Ticket moves to done.

The definition of done for this process means that:

* All changes have been made
* All changes have been tested by automation when applicable
* All changes have been reviewed and approved by development team
* All changes have been functionally tested by development team
* All changes have been functionally tested in an integration environment
* All changes have been non-functionally tested (e.g. performance) in an integration environment

## Issues with current process and statuses

* Tickets remain open and assigned to a developer after work has been completed. These tickets can remain open for weeks if not months. In most cases remain open far after when any additional developer work is needed
* If regressions occur, the original developer remains assigned and the ticket is reopened. It is unclear to the team, what can worked as tickets are assigned.
* The blocked / waiting is a catch all phase when work cannot be done at this time. Issues that are created during the "integration" testing phase, 
* Once a ticket is merged into main, any testing done on that feature is not testing only that feature; it is being tested with other ticket commits, so any issues that are encountered cannot accurately be done on the same ticket (applies to anything introduced into main).
* Violation of INVEST - Independent: A ticket that drives development, testing, and assuring prod deployment is not independent, since there should be a separate ticket for each task.
* Violation of INVEST - Estimable: Any estimation that is done for this ticket is done for only the implementation of the ticket, and the testing and any subsequent issue rework is not part of that estimation.  That part is, in fact, nearly impossible to estimate.
* Violation of INVEST - Small: While the actual work of the ticket may very well be small, adding anything and everything else that the ticket will require to assure that it is deployed is fairly monumental in comparison.
* This ticket workflow serves as a funnel for testing, when it should be configured to ensure _maximum feature delivery_.
* In scrum, you only receive points for completed stories.  Since you never work a ticket and deploy your software to prod in the same iteration, this workflow would mean that the team would only receive points during the iteration when the software was actually deployed.  I.e., nobody ever handles tickets this way.
* Corruption of insight - Issues and bugs should be worked against a bug ticket, not against an implementation ticket.  After all, how could a new implementation have a bug?
* Corruption of insight - No indication of how long implementation takes vs any of the follow-on stages since everything is lumped into a single ticket
* Corruption of insight - Ticket has a single assignee for entire duration, but that team member is not actively working the ticket for the entirety of its life-cycle; even if this is to be viewed as the responsible party, it is not true that the developer is responsible for the test phase.
* Work is often assigned to developers, when the agile way is for developers to sign up for work from the backlog in order of priority.
* This ticket flow continues to be highly controversial, and often consumes hours of time (even outside of meetings) for debate, so it appears to not work for the team, yet it persists and benefits from few iterative improvements.
* This flow emphasizes control over collaboration and it emphasizes that the ultimate goal is getting through the _release testing gate_, but it should emphasize the enabling of developers to work as unencumbered as possible, and it should underscore that the ultimate goal is to deliver features efficiently.
* The implied "definition of done" for this flow includes "ticket is deployed to customer", although the universally-accepted definition of done includes the team's requirements to merge their ticket branch back into the branch it came from.
