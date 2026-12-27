# orders-domain

> [!IMPORTANT]
> **The application was not built from the new specs.** This repository is one of them, and its first version is the tag `spec/2026-12`.
>
> `orders-checkout-service-java` was built from `orders-checkout-api` [`release/service-all/v0.2.0`](https://github.com/arcadia-editions/orders-checkout-api/tree/release/service-all/v0.2.0) and the flow of `arcadia-editions-architecture` [`baseline/place-order-flow-5`](https://github.com/arcadia-editions/arcadia-editions-architecture/tree/baseline/place-order-flow-5). The specs keep evolving, and the code is not rebuilt from them.

What the customer wants from an order, and how the system carries it out across the services.

It holds what belongs to the orders domain and not to one service. A use case, an event model or a flow is here when its first command is one of a service of this domain.

## Contents

- [business-flows/place-order-flow.zfl](business-flows/place-order-flow.zfl): from the checkout to the confirmation or the cancellation
- [use-cases/place-an-order.md](use-cases/place-an-order.md)
- [eventmodeling/customer-order.md](eventmodeling/customer-order.md)

The ZDLs and the API contracts are in the `-api` repository of each service, which must be cloned next to this one. The modular monolith has its own copy in `arcadia-editions-modulith-api`.

## Open questions

The event models, and the use cases that did not exist, were worked out from the ZDLs on 2026-12-27. They wait for a review.

1. No query shows the customer what is on sale, so nothing comes before the checkout.
2. Can the customer cancel an order? No command of theirs says so.
