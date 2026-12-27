# Customer: order a piece

What the customer sees and does to get a piece of a limited edition. What the system does between the order and its end is
in [PlaceOrderFlow](../business-flows/place-order-flow.zfl#PlaceOrderFlow).

## Place the order

The stock is reserved at once. When the edition is sold out there is no order, and the customer is told on the same page.

```mermaid
eventmodeling

tf 01 ui Customer.Checkout
tf 02 cmd OrdersCheckout.startOrderCheckout
tf 03 evt OrdersCheckout.OrderCreated ->> 02
tf 04 evt OrdersCheckout.StockUnavailable ->> 02
tf 05 rmo OrdersCheckout.Order ->> 02
tf 06 ui Customer.OrderStatus
```

## See how the order ended

Confirmed, or cancelled with its reason. The customer is also told by message.

```mermaid
eventmodeling

tf 01 rmo OrdersCheckout.getOrder
tf 02 ui Customer.OrderStatus
```
