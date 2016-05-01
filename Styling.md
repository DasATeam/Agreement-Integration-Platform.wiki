# Overview
In Agreement Integration Platform, we use [Bootstrap 3](http://getbootstrap.com/) grid system to help this application mobile friendly and faster development.

## Application
The application (when logged in) will always use header and footer to make it consistent.

### Header (app/views/layouts/application.html.erb)

    ...
    <nav class="navbar navbar-default">
      <div class="container">
        <div class="navbar-header">
          <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
          </button>
          <a class="navbar-brand" href="#"><img class="vt-logo" src="<%= request.base_url + '/assets/veritrans.png' %>"> | Agreement Integration Platform</a>
        </div>

        <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
          <ul class="nav navbar-nav navbar-right">
            <li><a href="/logout">Logout</a></li>
          </ul>
        </div>
      </div>
    </nav>
    ...

It will look like this:

## Yield (app/views/layouts/application.html.erb)

Yield is block where it will be append by your code (if you use application layout), we've added 25px vertical space on top and 100px on bottom to give space for your content.

    ...
    <div class="vertical-space" style="height:25px;"></div>
      <%= yield %>
    <div class="vertical-space" style="height:100px;"></div>
    ...

### Footer (app/views/layouts/application.html.erb)

    ...
    <footer class="footer">
      <div class="container">
        <p class="text-muted">Copyright &copy; 2016 The A Team.</p>
      </div>
    </footer>

It will look like this:

# First thing first

In default, your page will always use `application.html.erb` to wrap your content, so you don't need to add header and footer. Just start code your content.

## Use your own header and footer

If you want to use your own header and footer, make sure in the end of your controller when you load the view, add `render :layout => false` in the end of the code

    def index
      ... 
      render :layout => false
    end

## The container

Like bootstrap, for every beginning of the code you need to wrap it inside container. For most cases we use `.container` class from the css.

    <div class="container">
      ...
    </div>

# Layout structure

## Headings

Start your heading from `h3`, then increase step by step until `h6`. **It's important for the consistency**.

Example (app/views/agreement/new.html.erb)

    <div class="container">
      <h3>New Agreement</h3>
    ...

## Grid system

Like Bootstrap, to use grid system use `.row` class first, then define the size you want. For further explanation refers to [Bootstrap grid documentation](http://getbootstrap.com/css/#grid)

Example (app/views/agreement/info.html.erb)

    <div class="container">
      <h3>New Agreement - Success</h3>

      <div class="row">
        <div class="col-md-4">
          <h4>PKS Number:</h4>
        </div>
        <div class="col-md-4">
          <p><%= @agreement.pks_number %></p>
        </div>
      </div>
    ...

# Components

## Form

For styling form, we also refer to [Bootstrap form documentation](http://getbootstrap.com/css/#forms). But in order to work in Ruby on Rails you need to read this documentation

### Form header

Use Ruby on Rails `form_for` to begin your form tag. For example:

    <%= form_for(:form) do |f| %>
      ...
    <% end %>

### Input form

For every input form, make sure that you will add input label to the input form, then add them to class `.form-group`. For example:

    ...
    <div class="form-group">
      <%= f.label(:name, "Merchant's Name:") %>
      <%= f.text_field(:name, class: "form-control") %>
    </div>
    ...

As you can see, we use `f.label` because in the header we use `|f|` as the referrer to the `form_for`. Add the `:id` and label text after that (with "").

Then in `f.text_field` we need to specify the `:id`, and add `class: "form-control"` so it will use bootstrap styling.

### Checkbox

Make sure you will follow this proper style to produce perfectly styled code. Use `.checkbox` class to wrap a single checkbox. Then add `<label>`, inside label insert your `check_box_tag` with the `:id`. Then add your label text.

    ...
    <div class="checkbox">
      <label>
        <%= check_box_tag :has_agree %> I agree to the terms & conditions
      </label>
    </div>
    ...

### Validation states

Add this class `.has-warning`, `.has-error`, or `.has-success` alongside the `.form-group` class.

    ...
    <div class="form-group has-error">
      <%= f.label(:name, "Merchant's Name:") %>
      <%= f.text_field(:name, class: "form-control") %>
    </div>
    ...

### Submit

You can use variety of button classes in bootstrap (refer to [Bootstrap button documentation](http://getbootstrap.com/css/#buttons)), just make sure you add `:class =>` in `f.submit`

    ...
    <%= f.submit 'Upload', :class => 'btn btn-primary' %>
    ...

## Tabs

Refer to [Bootstrap nav-tab documentation](http://getbootstrap.com/components/#nav-tabs) for basic styling and [Bootstrap javascript tab documentation](http://getbootstrap.com/javascript/#tabs) if you want to use toggable tabs. You can use tab in order to give view option for user. For example in merchant details:

    ...
    <ul class="nav nav-tabs">
      <li class="active"><a data-toggle="tab" href="#summary">Summary</a></li>
      <li><a data-toggle="tab" href="#channels">Channels</a></li>
      <li><a data-toggle="tab" href="#tnc">Terms and Conditions</a></li>
    </ul>
    ...