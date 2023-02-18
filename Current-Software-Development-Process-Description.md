Welcome to the shits-and-giggles wiki!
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
