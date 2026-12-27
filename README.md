# orders-domain

> [!IMPORTANT]
> **The application was not built from the new specs.** This repository is one of them: `main` is the current spec, and `spec/2026-12` its first version.
>
> Which code corresponds to which tag of the specs is in the README of each service: [orders-checkout-service-java](https://github.com/arcadia-editions/orders-checkout-service-java). No code corresponds to this spec: the microservices stay at the original one. The implementation that is adapted to the new specs is [arcadia-editions-modulith-service-kotlin](https://github.com/arcadia-editions/arcadia-editions-modulith-service-kotlin), from `arcadia-editions-modulith-api`.

What the customer wants from an order, and how the system carries it out across the services.

It holds what belongs to the orders domain and not to one service. A use case, an event model or a flow is here when its first command is one of a service of this domain.

## Contents

- [business-flows/place-order-flow.zfl](business-flows/place-order-flow.zfl): from the checkout to the confirmation or the cancellation
- [use-cases/place-an-order.md](use-cases/place-an-order.md)
- [eventmodeling/customer-order.md](eventmodeling/customer-order.md)

The ZDLs and the API contracts are in the `-api` repository of each service, which must be cloned next to this one. The modular monolith has its own copy in `arcadia-editions-modulith-api`.

`spec/2026-12` was written against [orders-checkout-api 0.3.0](https://github.com/arcadia-editions/orders-checkout-api/tree/release/service-all/v0.3.0), [catalog-inventory-api 0.3.0](https://github.com/arcadia-editions/catalog-inventory-api/tree/release/service-all/v0.3.0), [payments-processing-api 0.3.0](https://github.com/arcadia-editions/payments-processing-api/tree/release/service-all/v0.3.0), [fulfillment-shipping-api 0.3.0](https://github.com/arcadia-editions/fulfillment-shipping-api/tree/release/service-all/v0.3.0), [notifications-consumer-api 0.3.0](https://github.com/arcadia-editions/notifications-consumer-api/tree/release/service-all/v0.3.0).

To see the models, open them in VS Code with the [ZenWave Platform](https://marketplace.visualstudio.com/items?itemName=ZenWave360.zenwave-platform) extension. The event models are Mermaid, so GitHub draws them too.

## Open questions

The event models, and the use cases that did not exist, were worked out from the ZDLs on 2026-12-27. They wait for a review.

1. No query shows the customer what is on sale, so nothing comes before the checkout.
2. Can the customer cancel an order? No command of theirs says so.
