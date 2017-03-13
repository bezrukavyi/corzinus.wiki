How i can add custom step?

For add custom step you need:
 1. Run `rails g corzinus:step STEP_NAME STEP_POSITION`

 STEP_POSITION can be from 0 to last step index. But we recommend adding it before complete or confirm step. You can do this by STEP_POSITION alias.

 | Alias     | Description                                
 | --------- | -------------------------------------------
 | `first`   | Add your `STEP_NAME` to first position in [checkout_steps](https://github.com/bezrukavyi/corzinus/wiki#configuration)
 | `default` | Add your `STEP_NAME` before confirm step in [checkout_steps](https://github.com/bezrukavyi/corzinus/wiki#configuration)

It will add to [checkout_steps](https://github.com/bezrukavyi/corzinus/wiki#configuration) STEP_NAME on STEP_POSITION in your corzinus initializer `config/initializers/corzinus.rb`

It will create:
  - [service](#service) for step's access
  - [command](#command) for step's action
  - [view](#view) for step

## Work with generated components

### Service
Step generator create service for validate access to your step in `app/services/corzinus/checkout/STEP_NAME_access_service.rb`
```ruby
module Corzinus
  module Checkout
    class "STEP_NAME"Service < AccessService

      def valid?
        true
      end

    end
  end
end

```
`"STEP_NAME"Service` extend by `AccessService`. In `valid?` you prescribe what need for make yout step considered fulfilled.

By default, for get access to some step `person` must be complete all previous steps. You can change this dependency with `step_dependencies`. You need redefine `step_dependencies` in your `"STEP_NAME"Service` by way that it return array of step which must `valid?` for your step
```ruby
...
Corzinus.checkout_steps = [:address, :delivery, :my_custom_step, :confirm, :complete]
...
def step_dependencies
  [:address]
end
...
```
This means that for get access to `:my_custom_step` the `person` must finish only `:address` step


### Command
Step generator create command for action in your step. Command file created in `app/commands/corzinus/checkout/STEP_NAME_step.rb`

```ruby
module Corzinus
  module Checkout
    class "STEP_NAME"Step < Rectify::Command
      attr_reader :order, :params, :person

      def initialize(options)
        @order = options[:order]
        @params = options[:params]
        @person = options[:person]
      end

      def call
        if form_valid? && update_order
          broadcast :valid
        else
          broadcast :invalid
        end
      end

      private

      def form_valid?
        true
      end

      def update_order
        true
      end
    end
  end
end

```
For more info in [Rectify::Commands](https://github.com/andypike/rectify#commands)


### View
Step generator create view for your step in `app/views/corzinus/checkouts/STEP_NAME.html.haml`
```
.container
  = render 'step_nav'

  = simple_form_for current_order, url: checkout_path, class: 'res-mb-100' do |field|

    -# TODO: Some fields

    .col-md-12.mb-40
      .center-block.corzinus-text-align.center
        = field.submit t('simple_form.titles.save_and_continue'),
          class: 'button btn btn-default mb-20'

```