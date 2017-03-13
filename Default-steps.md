By default `Checkout` сonsists of next steps
   - [Address](#address)
   - [Delivery](#delivery)
   - [Payment](#order)
   - [Confirm](#confirm)
   - [Complete](#complete)

## Address
On this step `person` must fill billing and shipping address. Address forms сonsists of next fields:
 - `:first_name`
 - `:last_name`
 - `:name`
 - `:city`
 - `:zip`
 - `:phone`

For more info about [Address](https://github.com/bezrukavyi/corzinus/wiki/Corinzus::Address) model

## Delivery
On this step `person` must choose Delivery service for shipping. Delivery services are displayed depending on the country selected in the shipping address.

`Delivery` model has attributes:
  - `string :name`
  - `decimal :price, precision: 10, scale: 2`
  - `integer :min_days`
  - `integer :max_days`

`Delivery` model has relationships:
  - `has_many :orders`
  - `belongs_to :country`

## Payment
On this step `person` fill credit card requisites:
  - `:number`
  - `:name`
  - `:month_year`
  - `:cvv`

Current step base by `CreditCard` model.

`CreditCard` model has attributes:
  - `string :number`
  - `string :name`
  - `string :cvv`
  - `string :month_year`

`CreditCard` model has relationships:
  - `belongs_to :person`
  - `has_many :orders`

## Confirm
On this step `person` must confirm entered data from previous steps
By default this page сonsists info about
- `billing address`
- `shipping address`
- `delivery service`
- `credit card with secure number`
- `added to order products`

## Complete
On this step `person` get message about success complete order and sent [letter](#dsadasd)
