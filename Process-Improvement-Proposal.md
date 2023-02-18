# Improving on our current process

When reviewing the identified [issues](Current-Software-Development-Process-Ticket-Workflow-Issues) with our current [SDP](Current-Software-Development-Process-Description), there are several key areas for improvement.  While improvement, within agile teams, is normally incremental, many improvements can be made that should instantly remove many of our pain points.  For this part of the discussion, we will use a practical example to illustrate how a particular requirement would be applied to an improved SDP.

Let's discuss these improvements in the context of a requirement to provide ontology information to services that utilize MKG data.

## User Stories in Jira
User stories are the organizational unit that describes features.  They are entered in Jira, and they provide insight into the life-cycle of feature inception through delivery.  They are not intended to define the implementation of a feature, and they are not intended to assign developers to a feature.  They may designate a point of contact on the team, the stakeholder(s) that are interested in the feature, and as much information as appropriate.

Since we realize the need to track a feature from its entry into our system, indicating that we are intending to work on the feature "soon", and throughout its life-cycle, until it is deployed, these user stories allow the feature to be tracked without impeding the completion of smaller work units (e.g., implementation) that contribute to a feature's delivery.

### Requirements -> User Stories
When we identify a requirement, it will be decomposed into features that are represented by user stories in Jira.  The user stories will use the standard format of "who, what, why".  For example, "As a CAM service that uses MKG data, I need information about the ontology, so that I know how to use the data. 

### User Story Descriptions
The user story format of "who, what, why", by itself, does not convey enough information to accurately satisfy a requirement in the vast majority of cases.  The description should provide adequate information for any team member, stakeholder, or customer to understand the expectations for fulfilling the requirement.  There is a balance between being descriptive and complete, and being overly technical.  Descriptions should inform customers and stakeholders well enough to provide the confidence that the team understands the requirement well enough to deliver what they want.  They should be complete enough so that the team can decompose the description into workable tasks that will accurately complete the story.

### User Story for Transparency
At any time, any interested party can view a user story and understand its disposition.  A user story, at any point in its life-cycle, will have one of the following statuses:
 - Not Started: A story is "Not Started" if no team member has began any of the workable tasks that will contribute to the story's completion.  While the majority of these workable tasks are in Gitlab, and are not directly associated with the story, team members will update the story's status when work begins.
 - In Progress: A story is "In Progress" if a team member has began any of the workable tasks that will contribute to the story's completion.
 - Ready for Release: A story is "Ready for Release" when the team has completed all workable tasks that contribute to the story's completion.  At this point, release-related tasks may begin (for this story) at any time.  (NOTE: [@predhme] Is there any value to replacing this with the statuses: "In Development", and "In Integration"?  It is not entirely necessary, but that might be valuable insight for the customer and stakeholders.  Is this state, or a replacement to indicate dev/int deployment, valuable from a transparency and insight perspective?)
 - Done: A story is "Done" when all release-related tasks have been completed, and the released version is deployed

### User Story sub-tasks / technical tasks
As indicated above, the development tasks will be separate from the user stories, and worked in Gitlab.  However, that does not prohibit a team member from adding a sub-task or technical task to the story.   Tasks may be added for administrative purposes, as long as they are not related to, assigned to, or maintained by, developers.  (NOTE: [@predhme] What do you think about this?  I can see how we might not want this, but if testing is not worked in a Gitlab ticket, it could be sub-tasked in the story, for example.)

## Tickets in Gitlab
Gitlab tickets are small units of (usually implementation) work, and they have a life-cycle that is separate from the Jira user stories to which they contribute.  Developers can independently work Gitlab tickets separately from the administrative tracking of a feature in its progression to deployment.

### Tickets become small and independent, as intended
User stories describe a feature, but the team needs actionable development tasks to implement the solution(s) that satisfy the feature.  A Jira user story is broken down into one (or more, as necessary) Gitlab tickets that describe the specifics of the implementation.  As agile best practices prescribe, all tickets should describe the smallest unit of work as possible to ensure the simplest approach and the fastest turn-around.  Unlike the current flow, these tickets begin with a branch off of the indicated source branch (default is to branch from main, unless otherwise specified) and tickets are done when it is determined that the branch is merged back into the source branch.  These tickets are not subjected to any non-development gates!

### Simplified ticket life-cycle to facilitate transparency and *completion*
Gitlab tickets have a very simple life-cycle.  The states are:
 - Not Started: Tickets with this state have not been started by any developer
 - In Progress: Tickets with this state have been started by a developer
 - Done: Tickets with this state have been completed, as designated by the team, and the ticket branch has been merged back into the source

### Developers sign up for work, rather than being assigned
When the Jira backlog is prioritized, it implies prioritization of the Gitlab backlog.  Therefore, any change in Jira prioritization necessitates a corresponding Gitlab backlog prioritization.  Any Gitlab ticket with a state of "Not Started" will not have an assignee, even if it (optionally) carries over the Jira user story POC.  When a developer chooses a highest-priority ticket, they assign it to themselves, and they move it to "In Progress", and work commences.

## What else?