If you're using [Devise](https://github.com/heartcombo/devise), you can overwrite your Devise mailer to use mail-notify for password reset emails etc.

[](https://github.com/heartcombo/devise/wiki/How-To:-Use-custom-mailer)



In `config/initializers/devise.rb`:

```ruby
config.mailer = 'MyCustomMailer'
```

Your custom mailer then 

```ruby
class DeviseMailer < Devise::Mailer
  def devise_mail(record, action, opts = {}, &block)
    initialize_from_record(record)
    view_mail(ENV['NOTIFY_TEMPLATE_ID'], headers_for(action, opts))
  end
end
```
