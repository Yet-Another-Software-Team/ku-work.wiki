## Development Process
- Development will follow an iterative process.
- Members are required to update their progress in the Discord group.
    - If the work can be observed online and tracked via Jira, members can skip reporting progress via Discord unless specifically requested.
    - If members are requested to report progress (e.g., if "no progress can be observed" online), they must be able to prove that progress is being made on the project.
- All features must be developed on the development branch and merged via Pull Request (PR).
    - Pull requests must be approved by at least 1 person. **The owner of the task cannot approve their own PR.**
- The following documentation must contain up-to-date data at all PRs:
    - `README.md`: The project will contain 3 `README.md` files, all of which must include prerequisites, installation guide, and instructions on how to run.
        1. Project root: overall application information
        2. `backend` directory: backend (Go) information
        3. `frontend` directory: frontend (Nuxt) information
    - API documentation: Contains data about API specification including date, request path, request type, request body, description, and notes. (Stored in the project wiki; notes must contain a link to the specific PR where the API is implemented if the branch hasn't been merged to main yet.)
- Under no circumstances should a member push directly to the main branch.
- Commit and Branch naming
    - Commit message will follow `<type>(<optional scope>): <description>` format, with following type
    - Branch name will follow `<type>/<description>` format with following type
        - `feat` Commits that add, adjust or remove a new feature to the API or UI
        - `fix` Commits that fix an API or UI bug of a preceded feat commit
        - `refactor` Commits that rewrite or restructure code without altering API or UI behavior
        - `perf` Commits are special type of refactor commits that specifically improve performance
        - `style` Commits that address code style (e.g., white-space, formatting, missing semi-colons) and do not affect application behavior
        - `test` Commits that add missing tests or correct existing ones
        - `docs` Commits that exclusively affect documentation
        - `build` Commits that affect build-related components such as build tools, dependencies, project version, CI/CD pipelines, ...
        - `ops` Commits that affect operational components like infrastructure, deployment, backup, recovery procedures, ...
        - `chore` Miscellaneous commits e.g. modifying .gitignore, ...


## Workflow
- Every member will meet and discuss every **Wednesday** after Colloborative Software Process class at Department of Computer Engineering Building for Sprint Retrospective and Sprint Planning.
- Communication and updates are done via Discord and Jira.
    - If a member is mentioned in Discord chat (via `@member_name`), the specified member must reply to the message or communicate with the person who mentioned them within 24 hours.
- Tasks are tracked via Jira.
- Defects and issues are recorded using GitHub's Issue Tracker.

## Team Values
- **Collaboration:** Open and respectful communication is expected at all times.
- **Accountability:** Each member is responsible for timely updates and task completion.
- **Transparency:** Progress and blockers are reported honestly in meetings and Discord.

## Tools & Platforms
- **Discord:** Main channel for communication and progress updates.
- **GitHub:** Source code management and issue tracking.
- **Jira:** Task tracking and project planning.

## Decision Making
Decisions are made by majority voting during weekly meetings. If a majority vote cannot be reached, the Project Lead makes the final call.

## Absence/Emergency Protocol
Members should notify the team in advance if they cannot attend a meeting or meet a deadline.

## Review & Retrospective
A retrospective will be held informally at the end of each sprint to review progress, discuss challenges, and plan improvements.