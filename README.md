# DELETE Forms and Requests

So far, we've worked with three pieces of the CRUD puzzle:

- Creating records, using HTTP `POST` requests.
- Reading records, using HTTP `GET` requests.
- Updating records, using HTTP `PATCH` requests.

One piece remains:

- Deleting records, using HTTP `DELETE` requests.

But, all is not well in Browsertown. In many cases, sending a request with the
`PATCH` or `DELETE` method will not work. In this lesson, we'll focus on
`DELETE`, but many of the same issues arise with `PATCH` requests, as well.

Why? What can we do as a workaround?

## Objectives

After this lesson, you'll be able to...

- Draw a `delete` route mapping to a `#destroy()` action
- Explain the problem with submitting `delete` requests
- Use `form_with` to build a delete form for an object
- Build a `#destroy()` action that finds the instance, destroys it, and redirects
  to the `index` action
- Use `button_to` (or `link_to`) with `method: :delete` to destroy an object without a form

## Ignorance is bliss

Before we dive into the problem with `DELETE` (and `PATCH`) requests, let's
proceed as if we were none the wiser, setting up our route and form as usual:

```ruby
# config/routes.rb
delete '/people/:id', to: 'people#destroy', as: 'person'
```

```erb
# app/views/people/show.html.erb

<h2><%= @person.name %></h2>
<%= @person.email %>
<%= form_with url: person_path(@person.id), method: :delete do %>
  <%= submit_tag "Delete #{@person.name}" %>
<% end %>
```

But, wait a minute... there's something weird about the output we get:

```html
<h2>Caligula</h2>
caligula@rome-circa-40-AD.com
<form accept-charset="UTF-8" action="/people/1" method="post">
  <input name="_method" type="hidden" value="delete" />
  <input name="utf8" type="hidden" value="&#x2713;" />
  <input name="authenticity_token" type="hidden" value="f755bb0ed134b76c432144748a6d4b7a7ddf2b71" />
  <input name="commit" type="submit" value="Delete Caligula" />
</form>
```

Enhance!

```html
<form accept-charset="UTF-8" action="/people/1" method="**post**">
  <input name="_method" type="hidden" value="**delete**" />
```

What's going on? Why the extra input?

## Programming is hard

Web developers love to be on the cutting edge. We hoover up new tools and
techniques and aren't afraid of breaking a few million eggs to figure out that
we actually have no idea how to make an omelette. Projects like Rails themselves
are a product of this incredible devotion to progress and automation.

**Browser** and **server** developers are the yin to the web developers' yang.
These are the people who own and maintain the tools themselves: Internet
Explorer, Firefox, Chrome, Apache, and so on.

When a web developer makes a mistake, it might affect the users of their site.

When a browser or server developer makes a mistake, it might affect
[**_over a billion people_**][abillion]!

Because of this, browser/server developers have to go slow. _Really_ slow. And
they have to resist the urge to release "duct tape" solutions because duct tape
doesn't scale to a billion users!

This means that, sometimes, incomplete solutions can remain in place for years,
or even decades, while the maintainers go back and forth trying to find a better
approach that won't open an eldritch portal to Bosch's [Garden of Earthly
Delights][ged].

## What's all this have to do with `DELETE` requests?

As of HTML5, forms officially do not support `DELETE` and `PATCH` for their methods.

There's no short and sweet answer to explain this. If you want to dive deep and
understand as much as possible about the decisions that went into it, you can
read more on [this illuminating StackExchange post][stack], but, for the
purposes of succinct explanation, you can always stick with the tried and true
"for historical reasons."

What you're seeing in the above `form_with` behavior is a **workaround**
implemented for us by Rails itself. With this in mind, we get the best of both
worlds:

- We get to be **good HTTP-abiding citizens** who use the correct request methods
  for their corresponding goals (`GET` for read, `PATCH` for update, and so on).
- We get to **maintain our sanity** and not worry about W3C drama while writing
  views.

## That's great. Can we actually delete something now?

Thus enlightened, we can (finally) proceed with our original goal:

```ruby
# app/controllers/people_controller.rb

  def destroy
    Person.find(params[:id]).destroy
    redirect_to people_url
  end
```

Nothing too special happening here except for a bit of method-chaining to
immediately destroy the found instance.

## Deleting from a List

As shown, you have to go to a user's `show` page to delete them. What if we want
an admin control panel where users can be deleted from a list?

The safest option in modern Rails is [`button_to`][btdoc], which renders a small
form (including the hidden `_method` and CSRF fields) wrapped around a single
button:

```erb
<!-- app/views/people/index.html.erb -->

<% @people.each do |person| %>
  <div class="person">
    <span><%= person.name %></span>
    <%= button_to "Delete", person, method: :delete, form: { data: { turbo_confirm: "Really?" } } %>
  </div>
<% end %>
```

The `turbo_confirm` data attribute pops up a confirmation window before the
request is sent, letting the user make sure they're ready to delete the record
forever (what a decision!).

### Deleting with a link

You can also delete via a link. In older versions of Rails this relied on
`rails-ujs` and the `method:` / `data-confirm` options. As of Rails 7,
[Turbo](https://turbo.hotwired.dev) handles this, so you use the `turbo_method`
and `turbo_confirm` data attributes instead:

```erb
<%= link_to "Delete", person, data: { turbo_method: :delete, turbo_confirm: "Really?" } %>
```

which generates:

```html
<a data-turbo-method="delete" data-turbo-confirm="Really?" href="/people/1">Delete</a>
```

Because a link is normally a `GET` request, Turbo's JavaScript intercepts the
click and submits it as a `DELETE` instead — and falls back to `GET` if
JavaScript is unavailable. That fragility is exactly why Rails treats `button_to`
(a real form) as the safer, more accessible default for destructive actions.

## Use button_to

A slight variation from the `link_to` method described above is using `button_to` to send a delete request.

Says the [documentation][btdoc]:

> \[`button_to`\] Generates a form containing a single button that submits to the URL created by the set of options.

As noted above, Rails treats `button_to` as the safer default for destructive actions. Here it is on its own, outside the context of an index list:

```ruby
<%= button_to "Delete Image", image_path(@image), method: :delete %>
```

As you can read in the documentation, or guess thanks to Ruby's simple syntax, the first argument is the button text; the second argument is an expression of a route, and `method` is used to tell the form to send its payload as an HTTP `DELETE` action.

[btdoc]: https://api.rubyonrails.org/v7.1.0/classes/ActionView/Helpers/UrlHelper.html#method-i-button_to
[ged]: https://www.khanacademy.org/humanities/renaissance-reformation/northern/hieronymus-bosch/a/bosch-the-garden-of-earthly-delights
[abillion]: http://venturebeat.com/2015/05/28/google-chrome-now-has-over-1-billion-users/
[stack]: http://programmers.stackexchange.com/questions/114156/why-are-there-are-no-put-and-delete-methods-on-html-forms
[link_to]: https://api.rubyonrails.org/v7.1.0/classes/ActionView/Helpers/UrlHelper.html#method-i-link_to
