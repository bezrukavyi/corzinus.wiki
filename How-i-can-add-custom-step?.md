How i can add custom step?

For add custom step you need:
 1. Run `rails g corzinus:step STEP_NAME STEP_POSITION`

 STEP_POSITION can be from 0 to last step index. But we recommend adding it before complete or confirm step. You can do this by STEP_POSITION alias.

 | Alias     | Description                                
 | --------- | -------------------------------------------
 | `first`   | Add your STEP_NAME to first position in [checkout_steps](https://github.com/bezrukavyi/corzinus/wiki#configuration)
 | `default` | Add your STEP_NAME before confirm step in [checkout_steps](https://github.com/bezrukavyi/corzinus/wiki#configuration)

It will add to checkouts_steps STEP_NAME on STEP_POSITION in your corzinus initializer `config/initializers/corzinus.rb`

It will create:
  - [validate service](#validate-service) for step's access in `app/services/corzinus/checkout/STEP_NAME_access_service.rb`
  - [command](#command) for step's action in `app/commands/corzinus/checkout/STEP_NAME_step.rb`
  - [view](#view) for step in `app/views/corzinus/checkouts/STEP_NAME.html.haml`

## Work with generated components

### Validate Service

### View
