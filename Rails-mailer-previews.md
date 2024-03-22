**Version 2 Feature!**

ActionMailer lets you preview email in Rails, find out more in the [Rails Guides](https://guides.rubyonrails.org/action_mailer_basics.html#previewing-emails).

Previews are 100% supported in Mail::Notify but it is worth nothing the following recomendations:

- By default, mailer previews are only enabled in the Rails development environment.
- In order to use previews you MUST have a Notify API key and the delivery method set to `:notify`. This is because Mail::Notify has to call the API to fetch previews before rendering them.
- We recommend using a `Test` API key everywhere except production.
- Becuase Mail::Notify fetches the preview from the API, you will see all of the actual content in the preview.
- Both plain text version and HTML versions of your mailers are in the preview.

## Previewing a template email

![template_email_html](https://github.com/dxw/mail-notify/assets/480578/6fb3eaea-ccc7-4dec-afa5-1411e89a3026)

![template_email_text](https://github.com/dxw/mail-notify/assets/480578/8398c556-abe7-4528-a0a6-0996029fe108)

## Previewing a view email

![view_email_html](https://github.com/dxw/mail-notify/assets/480578/770216f9-4091-4da2-930f-88f5a2dcd093)

![view_email_text](https://github.com/dxw/mail-notify/assets/480578/83a6a6db-c6d6-4ea7-8c8f-d75c226decf8)


