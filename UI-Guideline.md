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

### Yield (app/views/layouts/application.html.erb)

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

    ...
    <div class="container">
      <h3>New Agreement</h3>
    ...

## Grid system

Like Bootstrap, to use grid system use `.row` class first, then define the size you want. For further explanation refers to [Bootstrap grid documentation](http://getbootstrap.com/css/#grid)

Example (app/views/agreement/info.html.erb)

    ...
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

### Select

For select, you need to add `f.label` to give label and `f.select` from Ruby on Rails. Don't forget to add `class: "form-control" in order to styled with Bootstrap.

    ...
    <div class="form-group">
      <%= f.label(:ownership_type, "Ownership Type") %>
      <%= f.select(:ownership_type, options_for_select([['Pemilik', 1], ['Perusahaan', 2], ['Partnership', 3]], 1), {}, class: "form-control") %>
    </div>
    ...

### File upload

We've modified some classes in Bootstrap in order to be used alongside `f.file_field`. Take a look to this code:

    ...
    <%= form_for :document do |f| %>
      <div class="form-group">
        <%= f.label(:document, d.document_type.name) %>
        <% if d.path %>
          <div class="row">
            <div class="col-md-6">
              <p><%= image_tag(d.path, class: "img-responsive") %></p>
            </div>
          </div>
        <% else %>
          <p>Belum ada file yang diupload</p>
        <% end %>
        <p id="label_<%= d.id.to_s%>"></p>
        <%= f.label(d.id.to_s, "Choose File", class: "btn btn-default") %>
        <%= f.file_field(d.id.to_s, {style: "display:none;", onchange: "$('#label_#{d.id.to_s}').html($(this).val());"}) %>

        <%= f.submit 'Upload', :class => 'btn btn-primary' %>
      </div>
    <% end %>
    ...

First, use label to give information about file to upload.

Then we will use `if` clause whenever a file already uploaded and show the file to the user using `image_tag` with `class: "img-responsive". Else, tell them there's no file uploaded yet.

Then we will create file path text if a user already select a file. And use `f.label` as the button and hide `f.file_field`. Also we add `onchange` in `f.file_field` to add file path to the field specified before.

Then add `f.submit` using `:class => 'btn btn-primary`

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

For most cases, we use `.btn .btn-primary` as Submit button classes.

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

## Buttons

You can use variety of button classes in bootstrap (refer to [Bootstrap button documentation](http://getbootstrap.com/css/#buttons)). For most cases we use default size buttons.

## Vertical space

In cases you need extra vertical spacing to give room for your content, you can add this block of code:

    ...
    <div class="vertical-space" style="height:15em;"></div>
    ...

You can change `height` value with proper units size (in `em` or `px`)