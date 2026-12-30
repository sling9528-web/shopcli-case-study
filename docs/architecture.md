# ShopCLI architecture

[Back to the case study](../README.md)

## My role in system design

I led the work on the UML class diagram across multiple sprints. I also helped prepare the checkout sequence diagram and use case diagrams. We discussed architectural decisions as a team and recorded the rationale in architecture decision records (ADRs).

One recurring task was checking whether the diagrams still matched the code. For example, when product lookup moved from `CartService` to `ProductService`, the class diagram needed to show where that responsibility now belonged. Later, I updated the model to show how an order retains the details of each discount.

The diagrams below are simplified views of the system for this case study. They focus on checkout and omit unrelated commands and services.

## From a command to an order

A shopper can preview a price without placing an order. That distinction shaped how the team separated checkout calculations from order storage.

```mermaid
flowchart TD
    A["Shopper"] --> B["Typer checkout and payment commands"]
    B --> C["SessionManager validates access"]
    B --> D["CheckoutService"]
    D --> E["CartService checks the cart and stock"]
    D --> F["Discount strategies calculate deductions"]
    D --> G["WalletService checks and charges the wallet"]
    D --> H["OrderService saves and retrieves orders"]
    H --> I["JSON order history"]
```

The arrows show which components collaborate. A preview uses cart and discount logic. Payment also involves the wallet and order history.

## How a discount survives checkout

Suppose a shopper receives a 5% welcome discount on a $40.00 purchase. If the store later changes the promotion, the original order should still show the $2.00 deduction and the $38.00 total.

I added an `AppliedDiscount` model to capture the campaign name, display label and amount. Checkout and order records both carry these details. The order history can therefore show the original deductions without rerunning today's campaign rules.

```mermaid
classDiagram
    DiscountCampaign <|-- WelcomeCampaign
    DiscountCampaign <|-- SpendThresholdCampaign
    CheckoutService ..> DiscountCampaign : evaluates
    CheckoutService ..> AppliedDiscount : creates
    Checkout "1" --> "0..*" AppliedDiscount : lists
    Order "1" --> "0..*" AppliedDiscount : records
    OrderService ..> Order : stores
    class AppliedDiscount {
        name
        label
        amount
    }
```

## Decisions we made as a team

### ADR-001 – Separate order storage from checkout

**Decision.** We kept checkout and payment in `CheckoutService` and gave `OrderService` responsibility for saving and retrieving orders.

**Rationale.** We considered moving only the order queries. That would have left one service writing `orders.json` and another reading it. Keeping both operations together gives the team one place to change the file format and makes it easier to test order storage independently of payment.

**Trade-off.** Following an order from payment to storage now involves an extra service call. In return, developers working on checkout and order history can change their respective logic without editing the same class.

### ADR-002 – Recalculate checkout totals at payment

**Decision.** We keep the checkout preview temporary. When the shopper runs `shop pay`, the system checks stock again and recalculates the total from the current cart using the same discount rules as `shop checkout`.

**Rationale.** Each command runs in a separate process, so an in-memory preview cannot carry over to payment. Saving it to disk would require rules for deciding when a change in stock, price or discount eligibility makes it stale.

**Trade-off.** The system calculates discounts twice, and the final amount can differ from the preview. The payment command reports the final amount. Viewing a preview alone creates no order.

### ADR-003 – Use product IDs to resolve duplicate titles

**Decision.** We allow books to share a title. `shop products view` displays every exact title match with its product ID. If a title matches several books, `shop cart add` and `shop cart remove` list the options and leave the cart unchanged until the shopper retries with an ID.

**Rationale.** A bookshop can stock multiple editions of the same book. Picking the first match could silently add or remove the wrong edition. Showing all matches lets shoppers compare them before choosing.

**Trade-off.** An ambiguous title costs the shopper an extra command. A unique title still works in one step, and staff use an explicit product ID for stock updates.

### ADR-004 – Extract field validators from `AuthService`

**Decision.** We moved format checks for fields such as email, password and mobile number into shared functions in `src/utils/validators.py`. Checking whether an email address is already registered stayed in `AuthService` because it requires access to stored accounts.

**Rationale.** Registration and profile updates use the same format rules. The CLI can give immediate feedback as users enter details, and services can repeat the checks before saving. Each format rule can be tested without setting up a user store.

**Trade-off.** Developers need to know where each kind of check belongs. The distinction is whether the check can run on the supplied values alone or needs information from an existing account.

## Design checks

Two questions help explain the boundaries in these diagrams.

- **Which class owns the decision?** The welcome campaign checks eligibility. Checkout calls the campaign and records the deduction.
- **Which data must outlive the command?** The preview is temporary. The completed order retains the amounts and labels shown to the shopper.
