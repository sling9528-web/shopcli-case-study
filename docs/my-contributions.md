# My Contributions

[Back to the case study](../README.md)

## 1. Role and Responsibilities

I served as the Team Lead and a Python Developer for ShopCLI. Across three sprints, I led the detailed system design within the prescribed architectural framework, defining service responsibilities and class relationships in collaboration with the team.

I also led the development of UML class diagrams, implemented core application features and configured the continuous integration (CI) pipeline.

## 2. User Authentication and Access Control

I implemented user registration, login, session persistence across commands and role-based access control (RBAC). I used Python decorators and `SessionManager` to centralise permission checks and make them reusable across multiple commands.

This design separates permission checks from business logic. Staff stock updates and shopper checkout both use `ProductService.set_stock()`, while each command enforces its own access restrictions.

I also wrote automated tests to verify that `SessionManager.require_staff()` denies access to unauthenticated users and regular shoppers while allowing authorised staff to proceed.

## 3. Shopping Cart Management

I implemented core shopping cart functionality, including adding items, reducing item quantities and removing items. I also introduced per-account cart persistence, allowing users to retain their cart contents across sessions.

During Sprint 3, I moved `resolve_product()` from `CartService` to `ProductService` to adhere to the Single Responsibility Principle (SRP). This refactoring separated product lookup logic from cart management, improving code maintainability and reusability.

To ensure that the refactoring preserved existing behaviour, I ran the full automated test suite before and after the changes. All tests passed.

## 4. Discount Campaigns

I implemented a 5% welcome discount for shoppers who had never completed an order. The campaign checks purchase history and withholds the discount if the shopper has already completed a purchase or their order history is unverified.

I proposed the World Book Day promotion because it aligned with the bookshop’s products and audience. I worked with the team to define the discount rules and contributed to the code that applied discounts at checkout.

I implemented `WelcomeCampaign` as a subclass of the abstract base class `DiscountCampaign`. This use of the Strategy pattern follows the Open–Closed Principle (OCP). Developers can add and register a new campaign without changing the core checkout logic.

I also implemented the `AppliedDiscount` model to record each campaign’s name, display label and discount amount at the time of purchase. These details make each deduction traceable and keep historical orders accurate when campaign rules change.

## 5. Continuous Integration

I configured a GitLab CI pipeline to run static code analysis with Ruff, execute automated tests with pytest and verify that ShopCLI could be installed and launched without development dependencies.

To verify that a failed check would block a merge, we deliberately introduced an unused import in a separate merge request. The automated tests and installation check passed, but Ruff flagged the unused import and GitLab blocked the merge.

The pipeline helped the team apply consistent code quality standards and reduce the risk of introducing defects by catching issues before changes reached the main branch.

## 6. System Design and Team Leadership

I led the design and maintenance of the UML class diagrams, working with the team to define service responsibilities and relationships between classes. I also helped create sequence and use case diagrams and evaluated [architectural alternatives and technical trade-offs](architecture.md#decisions-we-made-as-a-team) with the team.

As the Sprint 3 deadline approached, feedback on earlier sprints added work to our delivery plan. I reprioritised tasks, reassigned them based on each team member’s workload and availability, and took on additional development work myself. We delivered the project before the deadline.
