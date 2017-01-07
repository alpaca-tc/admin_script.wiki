# Writing AdminScript

AdminScripts inherits from `AdminScript::Base`, live in your `app/models/admin_script` directory.
Once you define the model, view is automatically rendered.

`AdminScript::Base` includes `ActiveModel::Base`, `ActiveModel::Validations` and `ActiveModel::Validations::Callbacks`.

Available callbacks are `(after/before)_initialize` and `(after/before)_validation`.

```
# app/models/admin_script/expire_user_session.rb
module AdminScript
  class ExpireUserSession < AdminScript::Base
    self.description = 'Expire user session'

    # Define type attribute to cast user input.
    # the following defines `#id` and `#id=` as typecast method.
    type_attribute :id, :integer

    attr_reader :user

    validates :id, :user, presence: true
    before_validation :set_user

    def perform
      return false unless valid?
      user.expire_session!

      true
    end

    private

    def set_user
      @user = User.find_by(id: id) if id
    end
  end
end
```

---

## Example of views.

### GET /

`admin_script.admin_scripts_path` in your controller

<img width="1174" alt="index_example" src="https://cloud.githubusercontent.com/assets/1688137/21744311/16a78d14-d556-11e6-8a8c-28de536378d9.png">

### GET /:script_name/edit

`admin_script.edit_admin_script_path(AdminScript::ExpireUserSession)` in your controller

<img width="1175" alt="edit_page_example" src="https://cloud.githubusercontent.com/assets/1688137/21744312/16a9a3d8-d556-11e6-8c8c-5ae2b1145076.png">