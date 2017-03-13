# Address step
On this step you need fill billind and shipping address. Address form comprises of fields:
- `:first_name`
- `:last_name`
- `:name`
- `:city`
- `:zip`
- `:phone`
- `:country`

IMAGE

Current step based on `Corzinus::Address` model.
Address model has attributes:
- `string :first_name`
- `string :last_name`
- `string :name`
- `string :city`
- `string :zip`
- `string :phone`

##How you can use it?
### Work with relationships
You can use Corzinus helper `include Corzinus::Relatable::Address` for add relationship to your model
```ruby
...
include Corzinus::Relatable::Address

has_addresses # For has_one: :billing and :shipping addresses
has_addres :billing # or :shipping
...
```

### Work with address form object
You can generate instance variable of form object with Corzinus helpers.
You need include concern `Corzinus::AddressableAttrubutes` in your controller or something else.
```ruby
...
include Corzinus::AddressableAttrubutes
...
```
Then you have:

| Method                         | Description
| ------------------------------ | -------------------------------------------
| `addresses_by_model(object)`   | Return form object varibles `@billing` and `@shipping` from the `object` attributes
| `addresses_by_params(params)`  | Return form object varibles `@billing` and `@shipping` from `params`
| `address_by_params(params)`    | Return form object with name `params[:address_type]` from `params`
| `set_countries`                | Return all countries with :id, :name, :code in varible `@countries`

#### Work with address form object
Corzinus use [Rectify::Command](https://github.com/andypike/rectify#commands)
You can update object's address by use command `Corzinus::UpdateAddress`
```ruby
Corzinus::UpdateAddress.call(addressable: user, params: params)
```

### Full example
You can use corzinus address for your model
Full example for `User`:

In `models/user.rb`:
```ruby
class User < ApplicationRecord
  include Corzinus::Relatable::Address

  has_address :billing # or :shipping
end
```

In `controllers/users_controller.rb`
```ruby
class UsersController < ApplicationController
  include Corzinus::AddressableAttrubutes
  include Rectify::ControllerHelpers

  def edit
    addresses_by_model(current_user) #return instance varibles: @billing and @shipping form objects
    set_countries
  end

  def update
    Corzinus::UpdateAddress.call(addressable: current_user, params: params) do
      on(:valid) do
        redirect_to edit_user_path, notice: 'Success update',
      end
      on(:invalid) do |addresses|
        expose addresses #return instance varibles: @billing and @shipping form objects
        render :edit, alert: 'Failure update'
      end
    end
  end
end
```

In `views/users/edit.html.haml`
```
= simple_form_for @billing, url: user_path, method: :patch do |field|
  = render 'corzinus/addresses/fields', field: field, type: 'billing'
  = field.button :submit, 'Save'
```
