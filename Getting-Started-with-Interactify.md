# 1. Introduction 

Interactify is a Ruby gem designed to enhance Rails applications by simplifying complex business logic. 

It extends interactors with additional features like conditional execution and asynchronous processing, making your codebase easier to get an overview of.

# 2. Installation
To get started with Interactify, add it to your Gemfile and run the `bundle install` command:

```ruby
gem 'interactify'
```

Then, execute:

```bash
bundle install
```


# 3. Basic Setup
Begin by creating a new `Interactify`d Class. 

```ruby
class CreateUser
  include Interactify

  def call
    context.user = User.create(email: context.email)
  end
end
```

# 4. Using the DSL
Interactify's DSL builds on top of interactor and interactor-contracts and allows you to define complex workflows. 
Here's a basic example:

```ruby
class SignupUser
  include Interactify

  organize CreateUser, SendAddressConfirmationEmail, AssignOrderToUser, SetUserDashboardPath
end
```

This organizes `CreateUser` `SendAddressConfirmationEmail` and `AssignOrderToUser`, and `SetUserDashboardPath` into a single workflow.

# 5. Testing
```ruby
RSpec.describe SignupUser do
  let(:result) { CreateUser.call(params) }  
  let(:params) { { email: email } }
  let(:email) { 'test@example.com' }=

  it 'creates a user' do
    expect(result).to be_success
    expect(result.user).to be_a User
    expect(result.user.email).to eq email
  end
end
```

# 6. Running
To execute your interactor, simply call:

```ruby
def create
  @signup = SignupUser.call(params)

  if @signup.success?
    redirect_to @signup.user_dashboard_path
  else
    render :new
  end
end
```

