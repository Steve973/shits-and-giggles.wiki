# Improving on our current SDP (Software Development Plan)

When reviewing the identified [issues](Current-Software-Development-Process-Ticket-Workflow-Issues) with our current
[SDP](Current-Software-Development-Process-Description), there are several key areas for improvement.  While improvement,
within agile teams, is normally incremental, many improvements can be made simultaneously that should instantly remove
most of our pain points.  For this part of the discussion, we will use a practical example to illustrate how a particular
requirement would be applied to an improved SDP.

The one-sentence description of this ticket flow would be: Feature completion status transparency is achieved through
Jira user stories, and implementation work is independently managed through Gitlab tickets.  This keeps the concern of
implementing features separate from managing the deployment of features.  As long as the preconditions for work done by
developers are met, and then the developers meet the preconditions for testing, and then the testers meet the preconditions
for dev-ops to deploy the software, then everyone should be able to do their job independently of the jobs performed by
others.  To reiterate, our primary highest-level goal for our SDP should be to keep everything as simple as possible,
while ensuring that the preconditions are met for anyone's tasks or functions.  If anything in the proposed SDP does not
meet a team member's preconditions, then the SDP will be modified to provide a solution to correct the deficiency with
an approach that is as simple as possible.

Let's discuss these improvements in the context of a requirement to provide ontology information to services that utilize
knowledge graph data.

## User Stories in Jira
User stories are the organizational unit that describes features.  They are entered in Jira, and they provide insight
into the life-cycle of feature inception through delivery.  They are not intended to define the implementation of a feature,
and they are not intended to assign developers to a feature.  They may designate a point of contact on the team, the
stakeholder(s) that are interested in the feature, and as much information as appropriate.

Since we realize the need to track a feature from its entry into our system, indicating that we are intending to work on
the feature "soon", and throughout its life-cycle, until it is deployed, these user stories allow the feature to be tracked
without impeding the completion of smaller work units (e.g., implementation) that contribute to a feature's delivery.

### Requirements -> User Stories
When we identify a requirement, it will be decomposed into features that are represented by user stories in Jira.  The
user stories will use the standard format of "who, what, why".  For example, "As a CAM service that uses knowledge graph
data, I need information about the ontology, so that I know how to use the data. 

### User Story Descriptions
The user story format of "who, what, why", by itself, does not convey enough information to accurately satisfy a requirement
in the vast majority of cases.  The description should provide adequate information for any team member, stakeholder, or
customer to understand the expectations for fulfilling the requirement.  There is a balance between being descriptive and
complete, and being overly technical.  Descriptions should inform customers and stakeholders well enough to provide the
confidence that the team understands the requirement well enough to deliver what they want.  They should be complete enough
so that the team can decompose the description into workable tasks that will accurately complete the story.  To illustrate
this in terms of our ontology example, we might have a description that looks like this:

> We currently maintain various pieces of ontology information for each service that needs the information.  This makes
> it quite difficult to update the information in all places, and maintain accuracy and consistency.  These difficulties
> would be alleviated if we had a single location that contained all ontology information.
> 
> Create an ontology service that all interested services can consult and obtain the ontology information that they need
> to work with knowledge graph data.  This service should provide access points to the following items:
> - attribute predicates list
> - relationship predicates list
> - predicate domain and range
> - predicates by semantic type
> - the entire corpus of ontology information
> 
> Access to the aforementioned items include REST and JMS command endpoints.

### User Story Acceptance Criteria
Good user stories are accurate and _testable_.  Adding good acceptance criteria significantly enhances the accuracy and
testability of a user story.  Writing acceptance criteria is simple, but its constituent components are crucial:

| Acceptance Criteria Component | Purpose                                                                  |
|-------------------------------|--------------------------------------------------------------------------|
| Given / Precondition          | The application state or condition necessary to use or test the feature. |
| When / Stimulus               | The way to invoke the feature to use (or test) the feature.              |
| Then / Postcondition / Result | The result to expect after applying the prescribed stimulus.             |

Acceptance criteria can be provided before any work is started, and even before any implementation tasks are written in
Gitlab.  These initial acceptance criteria are helpful in the writing of accurate implementation tickets.  To facilitate
release testing, developers can add acceptance criteria to user stories to help test personnel to properly test the feature.

### User Story for Transparency
At any time, any interested party can view a user story and understand its disposition and progress.  A user story, at
any point in its life-cycle, will have one of the following statuses:

| State             | Description                                                                                                                                                                                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Not Started       | No team member has began any of the workable tasks that will contribute to the story's completion.  While the majority of these workable tasks are in Gitlab, and are not directly associated with the story, team members will update the story's status when work begins. |
| In Progress       | A team member has began any of the workable tasks that will contribute to the story's completion.                                                                                                                                                                           |
| Blocked           | An issue prevents work to progress on this feature, and requires intervention/facilitation.                                                                                                                                                                                 |
| Deployed To Dev   | Development work has concluded for any and all Gitlab tickets that support this feature, and the artifacts that have been produced from the main branch containing the merged code has been deployed to the team's development environment.                                 |
| Deployed to Int   | A release branch has been cut, containing the work from all Gitlab tickets that support this feature, and the artifacts that have been produced from the release branch containing the merged code has been deployed to the team's integration environment.                 |
| Ready for Release | The team has completed all workable tasks that contribute to the story's completion.  At this point, release-related tasks may begin (for this story) at any time.                                                                                                          |
| Done              | All release-related tasks have been completed, and the released version is deployed.                                                                                                                                                                                        |

(NOTE: [@predhme]: Since I know that you want to minimize ticket states, I need to explain why I have suggested six
potential states instead of the obvious three states of "Not Started", "In Progress" and "Done".  I am not sure about the
value of having the states of "Deployed to Dev", "Deployed to Int", and "Ready for Release", but I thought that they might
provide good insight to the customer and stakeholders.  For example, if someone sees that a story is "Deployed to Dev",
then they would understand that the feature represented by the story will be in the next release.)

### User Story sub-tasks / technical tasks
As indicated above, the development tasks will be separate from the user stories, and worked in Gitlab.  However, that
does not prohibit a team member from adding a sub-task or technical task to the story.   Tasks may be added for
administrative purposes, as long as they are not related to, assigned to, or maintained by, developers.
(NOTE: [@predhme] What do you think about this?  I can see how we might not want this, but if testing is not worked in a
Gitlab ticket, it could be sub-tasked in the story, for example.)  Our user story for the ontology requirement might
contain a task for conducting testing, or for coordinating deployments.

## Tickets in Gitlab
Gitlab tickets are small units of (usually implementation) work, and they have a life-cycle that is separate from the
Jira user stories to which they contribute.  Developers can independently work Gitlab tickets separately from the
administrative tracking of a feature in its progression to deployment.

### Tickets become small and independent, as intended
User stories describe a feature, but the team needs actionable development tasks to implement the solution(s) that satisfy
the feature.  A Jira user story is broken down into one (or more, as necessary) Gitlab tickets that describe the specifics
of the implementation.  As agile best practices prescribe, all tickets should describe the smallest unit of work as possible
to ensure the simplest approach and the fastest turn-around.  Unlike the current flow, these tickets begin with a branch
off of the indicated source branch (default is to branch from main, unless otherwise specified) and tickets are done when
it is determined that the branch is merged back into the source branch.  These tickets are not subjected to any
non-development gates!  Our user story for the ontology service might be broken down into Gitlab tasks:

| Title                                   | Purpose                                                                                                                                                                                                                                                                                  |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Create Ontology Definition              | Create a YAML definition that represents the knowledge graph ontology.                                                                                                                                                                                                                   |
| Create Ontology Model                   | Create protobuf definitions to model the YAML definition from the previous ticket.                                                                                                                                                                                                       |
| Create Ontology Service Skeleton        | Create a Spring Boot service with REST service methods and JMS commands that satisfy the requirements to access the ontology, but they should be placeholders, and they do not have to operate yet.  The service utilizes the protobuf definitions created in the Ontology Model ticket. |
| Implement Retrieval of Entire Ontology  | Enhance the Ontology Service skeleton to allow the retrieval of the entire ontology corpus.  When this is complete, other tickets (for other services) could use this preliminary service and begin integration.                                                                         |
| Implement Remainder of Ontology Service | Enhance the Ontology Service by implementing the other ontology access endpoints.                                                                                                                                                                                                        |

### Simplified ticket life-cycle to facilitate transparency and *completion*
Gitlab tickets have a very simple life-cycle.  The states are:

| State       | Description                                                                                                                                       |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Not Started | Ticket is unassigned and has not been started by any team member.                                                                                 |
| In Progress | Ticket is assigned and work has been started by the assignee.                                                                                     |
| Blocked     | An issue prevents work to progress on this ticket, and requires intervention/facilitation.                                                        |
| Done        | Work done by this ticket has undergone the criteria that designates it as done, and the ticket branchhas been merged back into its source branch. |

### Developers sign up for work, rather than being assigned
When the Jira backlog is prioritized, it implies prioritization of the Gitlab backlog.  Therefore, any change in Jira
prioritization necessitates a corresponding Gitlab backlog prioritization.  Any Gitlab ticket with a state of "Not Started"
will not have an assignee, even if it (optionally) carries over the Jira user story POC.  When a developer chooses a
highest-priority ticket, they assign it to themselves, and they move it to "In Progress", and work commences.

### Gitlab ticket completion and the facilitation of release testing
Progressing through a Gitlab ticket should include updates to the corresponding user story in Jira that specify how to
test the feature that you are implementing.  As the developer, you know how the implementation works, and you are the best
person to prescribe the preconditions, stimulus, and expected results for the test personnel to accurately assess the new
feature.  Add acceptance criteria to the user story, if applicable, along with unambiguous testing instructions in its
proper field in the Jira user story.


# Proposed definition of done
The definition of done for the proposed process is shortened from the current SDP to exclude steps that are required
after the changes have been merged into the source branch:

* All changes have been made.
* All changes have been tested by automation when applicable.
* All changes have been reviewed and approved by development team.
* All changes have been functionally tested by development team.
* All changes have been merged back into the source branch.
