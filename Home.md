Welcome to the Bayernstein wiki!

## Development and issue tracking
The progress is tracked and organised in the *Bayernstein Development Tracker* project, attached to the repository.  
The following guidelines apply.
### Planning
- **Drafts** are converted to **issues**, then they are active (and publicly visible in the Bayernstein repo).
- Every issue should have a **Type** (e.g. Feature), a **Status** (e.g. Backlog), at least one **Assignee**, and an **Iteration** (once planned/scheduled).  
Incomplete drafts/issues can be examined in the "**Loose ends**" project tab.
- Every issue may also have a **Priority**, **Size**, and/or **Estimate**, where it makes sense.
- The issue **description** should explain the purpose of it and include a *definition of done*, to clearly define the expected outcome.  
- The issues can/should be **labelled** by their domain(s), e.g. AI, Design, Rendering, Engine, Documentation, etc.

For issues directly created in the repository, the project and its fields (e.g. Type) can also be configured directly. If not, a workflow is set up to automatically add it to the project. It will then have (all) fields missing, and can be found in the **Loose ends** project tab.

### Implementation
- To link a branch to an issue, create a (draft) **pull request** with a [keyword reference](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) in the PR description (e.g. `closes #<issue_nr>` or `fixes #<issue_nr>`).  
Apart from the reference, the PR description usually doesn't need any other text (the issue is explained in its own description).
- The person implementing an issue should also add themselves as an assignee on the PR.
- Discussions **about an issue** should take place on the issue itself.
- Discussions/reviews **about the code** should take place on the PR accordingly.

### Naming conventions
- An **issue title** should be clear and concise, it should *not* contain any metadata (e.g. Type), those fields are configured via the project.
- A **pull request title** *should* include the type followed by the issue title (similar to Conventional Commits). This doesn't have to be exact, but is a good rule of thumb. Example: `feat: Add 2D screenspace rendering`
- **Commit messages** should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) standard.