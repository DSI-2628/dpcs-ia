# IB Computer Science IA — [Project title]

A simple working repository for an individual computational solution.
**Target: first assessment 2027 (SL or HL).** This is a teacher-created organizational scaffold, not an official IB template or markscheme.

## Project details

| Item | Details |
| --- | --- |
| Project title | [Replace] |
| Examination session | [May/November YYYY] |
| Problem being solved | [One or two sentences] |
| Intended users | [Use roles rather than personal names] |
| Programming language and version | [Replace] |
| Main libraries / framework | [Replace; include versions] |
| Current status | [Planning / design / development / testing / evaluation] |

## Start here

1. Create your own **private** repository using this template and give your teacher access.
2. Replace the project details above and start [Criterion A](docs/A-problem-specification.md).
3. Put your product code in `src/`; adapt its structure to your chosen technology.
4. Maintain [tests](tests/test-record.md), [development notes](docs/development-log.md), and [acknowledgements](docs/acknowledgements.md) as work happens.
5. Keep evidence in `evidence/` and link it to the relevant documentation.
6. Follow the [submission checklist](submission/README.md) when preparing the final files.

## Repository map

| Location | Purpose |
| --- | --- |
| `src/` | Product source code and assets |
| `tests/` | Test plan, results and any automated tests |
| `data/` | Synthetic sample data and database schema, if needed |
| `docs/` | Working drafts for criteria A–E, development log and acknowledgements |
| `evidence/` | Diagrams, screenshots and anonymized feedback |
| `submission/` | Checklist and locally prepared final exports |
| `.github/ISSUE_TEMPLATE/` | Optional task and bug templates |

## Documentation

- [A — Problem specification](docs/A-problem-specification.md)
- [B — Planning](docs/B-planning.md)
- [C — System overview](docs/C-system-overview.md)
- [D — Development](docs/D-development.md)
- [E — Evaluation](docs/E-evaluation.md)

These Markdown files are working drafts. You may instead maintain the written report in Word or another editor; avoid keeping conflicting copies. The repository itself is not the final IB submission.

## Install and run

Replace the placeholders with instructions someone else can follow:

1. **Prerequisites:** [OS, language/runtime and versions].
2. **Dependencies:** [Exact installation command].
3. **Configuration:** [Required settings; provide an `.env.example` with dummy values if relevant].
4. **Data setup:** [How to create the database / load synthetic sample data].
5. **Launch:** [Exact command and entry point].
6. **Tests:** [Exact command or manual procedure; expected outcome].

Record dependency versions using the manifest and lockfile appropriate to your technology. Choose the language appropriate to your product; this template does not require duplicate Java and Python implementations.

## Working habits

Commit after meaningful changes, with messages such as `Add date validation` or `Fix duplicate booking check`. Refer to success criteria using stable IDs such as `SC01` and tests using IDs such as `T01`. A useful evidence trail is SC01 → design → implementation → T01 → evaluation.

Keep passwords, API keys and identifiable user data out of commits. `.gitignore` is a convenience, not a privacy guarantee: it does not remove files already tracked by Git. Use synthetic sample data and anonymize screenshots and feedback before committing.

The product and report must be your own work. Record external code, libraries, assets and any AI assistance in [acknowledgements](docs/acknowledgements.md), following your school's current guidance. A commit history supports discussion of progress; it does not by itself prove authorship.

## Teacher setup

Upload the contents of this folder to a new GitHub repository, including `.github/` and `.gitignore`. In **Settings → General**, enable **Template repository**. Students then select **Use this template → Create a new repository**, choose private visibility, and add you as a collaborator. Each student develops an individual product. The template supplies organization and prompts, not a prebuilt assessed solution.

Optional: use GitHub Issues for tasks and defects. Branching workflows and automated testing are useful when appropriate, but are not required by this scaffold. Remove unused folders; add technology-specific folders only when needed.

Before distributing, check the assessment session and your school's current submission instructions. Folder names, development logs and issue templates here are teaching choices, not additional IB requirements.

## Sources

Checked 3 December 2026:
- [IB: computer science course updates](https://www.ibo.org/university-admission/latest-curriculum-updates/computer-science-updates/)
- [IB: 2027 computer science examiner instructions](https://ibpublishing.ibo.org/exinst/apps/exinst/index.html?chapter=3&doc=EX_instructions_2027_e&part=11)
- [GitHub: creating a template repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository)
- [GitHub: creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)
