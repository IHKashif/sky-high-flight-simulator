# Sky-High: product documentation

How Sky-High is planned, specified, tested and decided. Status: 29 December 2026.

| Document | What it answers |
|---|---|
| [Product brief](product-brief.md) | Who it is for, what it should achieve, what is in and out of scope |
| [Requirements](requirements.md) | What the game must do, with priority, status and a link to each user story |
| [Roadmap](roadmap.md) | What comes next, in which order, and why |
| [Test report](test-report.md) | What was tested for the second Rome release, and what was not |
| [Decisions and risks](decisions-and-risks.md) | Choices made, open risks and assumptions |
| [Changelog](../CHANGELOG.md) | What each release changed for players |

## How the work runs

1. **Idea or feedback** becomes an issue with a user story, a reason and acceptance criteria.
2. **Priority** follows MoSCoW: must have, should have, could have. Size is S, M or L.
3. **Ready** means the story has testable acceptance criteria, known dependencies and an agreed scope.
4. **Build** happens on a private version. I play-test it and send feedback until the criteria are met.
5. **Done** means every acceptance criterion passes, the full test set still passes, data sources are credited, and the README and changelog are up to date.
6. **Release** is a separate decision. Nothing goes public until I give the go-ahead.

**Roles:** Ilhamul Huq is product owner, business analyst and tester: concept, requirements, priorities, play testing and release decisions. Claude is the coding partner and runs the automated tests.
