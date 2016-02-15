##### References:
http://apidock.com/rails/ActionView/Helpers/FormHelper/fields_for

Getting relationships configured correctly to work with the views is a serious pain.  The gist of it is to take care of the following critical points:

* Within the edit form, include `@warrior.items.each do |x|`

A view might work like below:

(app/views/warriors/_form.html.erb)
```
<%= simple_form_for([@warrior, @warrior.items]) do |f| %>
  <%= f.error_notification %>
  <%= f.hidden_field :period, value: @fab.period %>


  <div class="form-inputs">
    <div>Warrior:
      <span><%= @warrior.name %></span>
    </div>

    <div>Inventory:
      <% @warrior.items.each do |x| %>
        <%= f.fields_for(:items, x) do |builder| %>
          <%= render 'item_fields', :f => builder, :x => x %>
        <% end %>
      <% end %>
    </div>
    
  </div>

  <div class="form-actions">
    <%= f.button :submit %>
  </div>
<% end %>
```

(app/views/warrior/_item_fields.html.erb)
```
<%= f.hidden_field :internal_thing, value: x.internal_thing %>
<div>
  Name:
  <%= f.text_field :name %>
</div>
```

