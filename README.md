# ShopCLI — A Python Bookshop Case Study

**Team Lead and Python Developer** · Monash University · FIT5136 Software Engineering · Semester 2, 2026

Our team built a command-line bookshop where shoppers could browse books, manage a cart, pay from a wallet and review orders. Staff could manage stock and discount campaigns. I led the team and contributed code across three sprints, from account access to checkout discounts and GitLab CI.

This case study highlights my contributions to a team project. The original coursework and source code remain in the university GitLab repository.

## Explore the Case Study

| Document | Description |
|---|---|
| [System Architecture](docs/architecture.md) | System design, UML diagrams and architectural trade-offs. |
| [My Contributions](docs/my-contributions.md) | Technical implementation, engineering decisions and team leadership. |
| [CI Pipeline](docs/ci-pipeline.md) | Automated testing, code quality checks and pipeline validation. |

## My contributions

| Area | What I delivered |
|---|---|
| Accounts and access | Implemented five user stories covering shopper registration, login, session persistence, sign-in requirements and staff-only commands. |
| Shopping cart | Implemented adding books, reducing quantities and removing items. Moved product lookup into the product service so the cart could focus on cart operations. |
| Promotions and orders | Built a first-order welcome discount and recorded individual discounts so shoppers could see each deduction at checkout and in their order history. |
| Continuous integration | Configured GitLab CI to check code quality, run automated tests and verify a clean installation. |
| UML Class Modelling | Led the development and maintenance of UML class diagrams across multiple sprints, keeping the design aligned with the implementation. |
| System Design Documentation | Contributed to sequence and use case diagrams showing how shoppers and staff interact with the system. |
| Architectural Decision-Making | Evaluated technical trade-offs with the team and agreed on design decisions in group discussions. |

## How the welcome discount works

A shopper can register, fill a cart and leave without buying anything. For the welcome offer, the question was whether the shopper had **completed an order**. Account age alone could not answer it.

I implemented the welcome offer as a separate discount strategy. With the campaign enabled, the rule works as follows.

| Order history | Welcome discount |
|---|---|
| No completed orders | Apply 5% to the current total |
| At least one completed order | No discount |
| History has not been checked | Withhold the discount until eligibility is known |

For example, on a $40.00 order with no other discounts, an eligible shopper sees a $2.00 welcome discount and a $38.00 total. After successful payment, the system marks the shopper as returning.

I wrote tests for first-time and returning shoppers, unknown order history, disabled campaigns and rounding to the nearest cent.

## How we verified the CI pipeline

I configured three checks for merge requests, pushes to the default branch and tags.

| Check | What it verifies |
|---|---|
| Ruff | The code meets the project's linting rules. |
| pytest | The automated test suite passes. |
| Clean install | The bookshop installs without development dependencies and the `shop --help` command runs. |

We tested the merge rule by deliberately adding an unused import in a separate merge request. Ruff flagged the import. The tests and installation check passed, but GitLab blocked the merge. We closed the request without merging it and confirmed that all three checks passed on the main branch.

## Technology

Python 3.10+, Typer, JSON, Decimal, pytest, Ruff, uv and GitLab CI.
