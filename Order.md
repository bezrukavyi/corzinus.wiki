# Order
Corzinus::Order is base model of Corzinus.

Order has attributes:
- `string :state`
- `decimal :total_price`
- `boolean :use_base_address`

Order has relationships:
- `person`
- `delivery`
- `credit_card`
- `coupon`
- `order_items`

Order has 5 states by gem [Aasm](#https://github.com/aasm/aasm)

| State          | Description                                
| -------------- | -------------------------------------------
| `:in_progress` | User don't complete order (**default state**)
| `:processing`  | User completed order and this order sent to administrator for processing
| `:in_transit`  | Order in transit
| `:delivered`   | Order delivered to the customer (**finish state**)
| `:canceled`    | Canceled by the manager (**finish state**)

You can change this states by aasm-transactions

| Event          | Changing state                                
| -------------- | -------------------------------------------
| `:confirm`     | from: `:in_progress` to: `:processing`
| `:sent`        | from: `:processing` to: `:in_transit`
| `:delivered`   | from: `:in_transit` to: `:delivered`
| `:cancel`      | from: `:processing` to: `:canceled`