## Udpate March 2024

We've managed to resolve all the issues, using the `preview_interceptors` means we only call Notify when previewing and then when sending.

----

Thoughts on what this might look like.

The goal of this gem is broadly to make sending emails from a Rails application via Notify as simple as possible.

The two main features currently supported are:

- sending an email from a Rails application via Notify
- ability to preview the email inside the Rails application environment

The first feature is very straight forward, we register the new delviery method and when sending call the Notify API.

Previews on the other hand are very complicated! The current implementation relies on `prepending` the controller that renders the previews and is broken from Rails 7.1.3. We have a prototype of a different approach to this that has better support and does not prepend anything - but it has one drawback; ActionMailer assumes that the content of the email is being created within the Rails application, this is never the case with Notify (even using a view, we send the contents of the view to Notify) and it is for this reason we have to render the email before it gets sent, for us that means calling the Notify API to fetch a preivew.

The upshot of all this is that we will have to make two calls to the Notify API to send an email:

1. to render the email (which is only required to preview)
2. to send the email

Whilst this is not terrible, it is not ideal. We are struggling to find a nice way to decide if we are sending or previewing as under more usual context, this would not be desirable behaviour inside ActionMailer.

As a start we could:

- release v2 without preview support at all
- release v2 with preview support and accept that the two API calls are part of the deal
- find a nice way to deal with this issue

It feels right that we at least start the road to v2 by cleaning up the code and improving the Notify client.