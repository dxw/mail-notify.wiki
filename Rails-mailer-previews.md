**Version 2 Feature!**

ActionMailer lets you preview email in Rails, find out more in the [Rails Guides](https://guides.rubyonrails.org/action_mailer_basics.html#previewing-emails).

Previews are 100% supported in Mail::Notify but it is worth nothing the following recomendations:

By default, mailer previews are only enabled in the Rails development environment.

In order to use previews you MUST have a Notify API key and the delivery method set to `:notify`. This is because Mail::Notify has to call the API to fetch previews before rendering them.

We recommend using a `Test` API key everywhere except production.

Becuase Mail::Notify fetches the preview from the API, you will see all of the actual content in the preview.

Both plain text version and HTML versions of your mailers are in the preview.

