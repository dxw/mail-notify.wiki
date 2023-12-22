## About the two versions:

### A 'View' email

The expectation here is that that the body of the email in Notify will be replaced by the contents of your view erb file in Rails.

Rails previews will show the body here becuase it is simply a view to render.

### A 'Template' email

The expectation here is that the body of the email is authored in Notify, you can send personalisation to customise the body.

Rails previews will be empty because the content is in Notify, you can see the personalisation options in the 'show all headers' dropdown.

## Notify previews

The Notify client can generate a preivew, see:

https://docs.notifications.service.gov.uk/ruby.html#generate-a-preview-template

It looks like we try and use this to set the Rails preview here:

https://github.com/dxw/mail-notify/blob/2018b30d3be6e884803869537026e6457184269b/lib/mail/notify/delivery_method.rb#L20

If this currently works, we should try and replicate in the new version?

This is the internal template used to generate an email preview - the instance variables help to debug:

https://github.com/rails/rails/blob/main/railties/lib/rails/templates/rails/mailers/email.html.erb

The controller that renders the preview and that we have to overide:

https://github.com/rails/rails/blob/main/railties/lib/rails/mailers_controller.rb#L81
