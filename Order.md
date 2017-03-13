# Order
`Corzinus::Order` is base model of Corzinus. It use in `Cart` and `Checkout`.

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

Order has useful methods:

| Method                                     | Description                     
| -------------------------------------------| -------------------------------------------
| `add_item!(productable, quantity)`         | Add to order prodcut `productable` with `quantity` count and order added item. If product exist in order, this method increment `quantity`
| `merge_order!(order)`                      | Merge order items from `order` to order on which this method was called
| `items_count`                              | Return summary count of products in order
| `sub_total`                                | Return sub total cost of products in order
| `calc_total_cost(additions)`               | Return sub total cost with cost of additions. By default `order` has `delivery_cost` and `coupon_cost`

After run `rails g corzine` to your `person` model([configuration](#https://github.com/bezrukavyi/corzinus/wiki#configuration)) will add necessary relationship
```ruby
...
include Corzinus::Relatable::Order

has_orders
...
```
`person` also will get few useful method for work with `order`

| Method                         | Description                     
| -------------------------------| -------------------------------------------
| `order_in_progress`            | Return last order `in_progress` state if absent create new order
| `complete_order`               | Return last order in `processing` state
| `purchase(productable)`        | Return delivered orders in which `person` manage purchase of `productable`
| `bought_product?(productable)` | Return true if `person` bought `productable`
