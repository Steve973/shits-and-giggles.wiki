# Issues with current process

## Problems with ticket states/phases
* Since a ticket already implies that the work is planned and "to-do", this is redundant and only apparently serves to
maintain items in the backlog that should be removed because they are not intended to be worked anytime in the foreseeable
future.
* The "Blocked/Waiting" status is overloaded. Tickets in this status are either items that cannot be worked (e.g. waiting
for external dependency) and tickets that need to be "evaluated" by the software engineering team. 
* Planned is our way of indicating that a ticket is ready to be worked and is scheduled to be worked before others. But
the ticket may not include the necessary details for any software engineer to begin working. 
* The "IN TEST" phase is misleading. Tickets can remain in this status for long periods for time, but no work is being
performed. This status is intended to mean that a formal release was created, and all artifacts were deployed to an
integration/pre-production environment. In this environment, all regression tests, functional tests, and non-functional
tests are performed. This should be the final check for a release, but not for a ticket. The regression and functional
testing should be done earlier with the feature changes isolated (but including the latest main) to ensure that misbehavior
can be accurately attributed to the changes made.

## Problems with transparency and insight into team progress
* Corruption of insight - Issues and bugs should be worked against a bug ticket, not against an implementation ticket.
  After all, how could a new implementation have a bug?
* Corruption of insight - No indication of how long implementation takes vs any of the follow-on stages since everything
  is lumped into a single ticket
* Corruption of insight - Ticket has a single assignee for entire duration, but that team member is not actively working
  the ticket for the entirety of its life-cycle; even if this is to be viewed as the responsible party, it is not true that
  the developer is responsible for the test phase.

## Violations of INVEST principle
* Not Independent: A ticket that drives development, testing, and assuring prod deployment is not
  independent, since there should be a separate ticket for each task.
* Not Estimable: Any estimation that is done for this ticket is done for only the implementation of the
  ticket, and the testing and any subsequent issue rework is not part of that estimation.  That part is, in fact, nearly
  impossible to estimate.
* Not Small: While the actual work of the ticket may very well be small, adding anything and everything
  else that the ticket will require to assure that it is deployed is fairly monumental in comparison.

## Symptoms of being non-agile
* This ticket workflow serves as a funnel for testing, when it should be configured to ensure _maximum feature delivery_.
* In scrum, you only receive points for completed stories.  Since you never work a ticket and deploy your software to
prod in the same iteration, this workflow would mean that the team would only receive points during the iteration when
the software was actually deployed.  I.e., nobody ever handles tickets this way.
* Work is often assigned to developers, when the agile way is for developers to sign up for work from the backlog in order
of priority.
* This ticket flow continues to be highly controversial, and often consumes hours of time (even outside of meetings) for
debate, so it appears to not work for the team, yet it persists and benefits from few iterative improvements.
* This flow emphasizes control over collaboration, and it emphasizes that the ultimate goal is getting through the
_release testing gate_, but it should emphasize the enabling of developers to work as unencumbered as possible, and it
should underscore that the ultimate goal is to deliver features efficiently.
* The implied "definition of done" for this flow includes "ticket is deployed to customer", although the universally-accepted
definition of done includes the team's requirements to merge their ticket branch back into the branch it came from.
