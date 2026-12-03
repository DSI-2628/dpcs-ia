# DSI Typing

**Typing practice and assessment for the DSI school community.**

DSI Typing (TypingDSI) is a web application designed to help students practise typing, complete typing tests, and receive feedback on their speed and accuracy. It brings school account access, saved results, leaderboards, and word-list management into one platform.

> **About this example:** This filled README demonstrates how to present DSI Typing using the IB Computer Science IA repository template. The scope and acceptance checks below describe the example project; they are not a verified record of completed features or passed tests. Installation details must be checked against the actual source repository before treating this as a deployment guide.

## Project overview

| Item | Description |
| --- | --- |
| Project | DSI Typing |
| Developer | Joseph Then |
| Context | School ICT teaching, typing practice, and assessment |
| Intended users | Students, staff, and authorized administrators |
| Main framework | Next.js with React and the App Router |
| Authentication | School LDAP authentication with student/staff selection |
| Data storage | SQLite |
| Documentation format | IB Computer Science IA-style sections A–E |

## Problem and purpose

Students need opportunities to develop typing fluency and receive clear feedback. Teachers need a consistent way to collect typing results and review performance. A school platform can also use word lists chosen for the learners rather than relying entirely on an external service's content and account system.

The project aims to provide an accessible browser-based typing experience connected to school accounts. Its educational purpose is to support practice and assessment; whether it improves typing performance would require evidence collected over time.

## Example project scope

| Feature | Intended behaviour |
| --- | --- |
| School login | Students and staff sign in using their school accounts and the appropriate account type. |
| Typing test | Users type a displayed passage or word list and receive speed and accuracy results. |
| Saved results | An authenticated user can save an eligible completed attempt to SQLite. |
| Leaderboard | Users can view and filter ranked results using the available controls. |
| Word-list management | Authorized administrators can create, view, update, and delete word lists. |
| Access control | Protected pages and operations are restricted to the appropriate users. |

## Example success criteria

These are proposed acceptance criteria for this teaching example. Record actual outcomes in the test record.

| ID | Success criterion | Verification |
| --- | --- | --- |
| SC01 | A valid school account can sign in using the correct student/staff option; invalid credentials are rejected. | Test authorized accounts and invalid credentials for both account types. |
| SC02 | A completed typing attempt displays WPM and accuracy consistent with the documented calculation rules. | Compare outputs with independently calculated results for fixed inputs and elapsed times. |
| SC03 | An eligible saved result remains available after the page is reloaded and is associated with the authenticated user. | Complete, save, reload, and inspect the stored record. |
| SC04 | The leaderboard displays the records matching the selected filter in the documented ranking order. | Compare the displayed results against a synthetic dataset. |
| SC05 | An administrator can create, edit, and delete a word list, with each change persisting after reload. | Perform and verify all three operations using test content. |
| SC06 | An ordinary student cannot perform administrator operations through either the interface or direct requests. | Attempt protected operations using a student session and check that stored data is unchanged. |
| SC07 | An unauthenticated result submission is rejected and creates no database record. | Send a submission without a valid session and inspect the response and database. |

## System overview

The browser presents the typing interface and captures input and timing information. The Next.js application handles pages and server-side requests. Authentication checks the selected school account against LDAP; the student and staff selections correspond to different directory organizational units. SQLite stores the application's persistent records.

For the example design, the main components are authentication, typing-test logic, result storage, leaderboard queries, and administrative word-list management. Their interfaces and data flow belong in Criterion C; the implemented algorithms and technical decisions belong in Criterion D.

## Repository organization

The following layout follows the accompanying IA template. Adapt the application folders to the real Next.js project structure.

| Location | Purpose |
| --- | --- |
| `src/` | Application source, typing logic, server handlers, and interface components |
| `tests/` | Test records and any automated tests |
| `data/` | Synthetic sample data and database schema/setup files |
| `docs/` | IA drafts, development log, and acknowledgements |
| `evidence/` | Relevant diagrams, screenshots, anonymized feedback, and video planning |
| `submission/` | Final submission preparation checklist |

## Installation and local development

**Example setup:** These commands assume an existing npm-based Next.js application with the conventional `dev`, `build`, and `start` scripts. Check `package.json`, the lockfile, and the database setup in the actual project. This README and the IA scaffold alone do not contain a runnable application.

1. Clone or download the actual DSI Typing application repository and open a terminal in its root folder.
2. Install the Node.js version supported by the project's pinned Next.js version.
3. Install the dependencies:

   ```bash
   npm install
   ```

4. Configure the settings read by the application's source code, using its environment example if available. These include the LDAP connection details, authentication/session secrets, and database location. Keep real values in local configuration outside version control. Exact variable names depend on the implementation.
5. Follow the repository's database initialization or migration procedure and load synthetic test data. An initialization command is not supplied here because the database library and migration tooling have not been verified.
6. Ensure the server can reach the school's LDAP service when testing school login.
7. Start the development server:

   ```bash
   npm run dev
   ```

8. Open the local address shown in the terminal, normally `http://localhost:3000`.

For an application configured with the conventional production scripts:

```bash
npm run build
npm run start
```

Build success does not verify authentication, database initialization, or deployment configuration. The command conventions are described in the [Next.js installation documentation](https://nextjs.org/docs/app/getting-started/installation).

## Testing

Use the [test record](tests/test-record.md) to record inputs, expected and actual results, evidence, fixes, and retests. The verification column in the success-criteria table supplies the starting checks.

Typing calculations should be documented precisely, including the definition of a word, treatment of spaces and punctuation, timing boundaries, and treatment of corrected errors. Test against those rules rather than assuming another typing website uses the same calculation.

Use synthetic accounts or approved test accounts and synthetic result data. No test results or performance claims are asserted by this README.

## IA documentation

| Section | Focus for DSI Typing |
| --- | --- |
| [A — Problem specification](docs/A-problem-specification.md) | Educational problem, measurable requirements, success criteria, and computational context |
| [B — Planning](docs/B-planning.md) | Decomposition of authentication, typing, storage, leaderboard, and administration work |
| [C — System overview](docs/C-system-overview.md) | Component model, interfaces, data design, typing algorithms, and testing strategy |
| [D — Development](docs/D-development.md) | Actual implementation choices, algorithm explanations, testing evidence, and refinements |
| [E — Evaluation](docs/E-evaluation.md) | Evidence-based judgment against each success criterion and justified improvements |

Keep brief decisions in the [development log](docs/development-log.md) and record external code, assets, libraries, and assistance in [acknowledgements](docs/acknowledgements.md). Follow the [submission checklist](submission/README.md) when preparing the final assessment files.

## Data and access

Keep LDAP credentials, session secrets, identifiable student results, and live database files out of the repository. Use anonymized evidence in documentation. Authorization checks must be enforced on the server for protected operations.

## Author

Developed by **Joseph Then** for the DSI school community. This README is an illustrative teaching example based on that project; students should document their own individual solutions and evidence.
