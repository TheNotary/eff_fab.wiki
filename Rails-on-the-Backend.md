An app should really begin with a spec that meets the needs of the end users who desire the app to be built.  After that, the database is lightly planned out.  


##### The Backend Development Cycle (early game)
- List specifications of the desired app (may come from consultation with end users)
- Plan out the database and models (perhaps on paper)
- Queue up and execute the commands for generating the `scaffolding` of the app on the CLI
- Flesh out the logic in the `app/models/` files that were generated via the scaffolding command
- Ensure tests pass

##### Backend Development Cycle (late game)
- Begin adding/ tweaking high level integration tests that involve the front end
- Create new issues on gh, that involve adding new features
- Write a test for the new feature
- Add the functionality to resolve the issue that will pass the test `app/models/ `


# The Scaffold Command

Rails has an (optional) CLI tool that allows the developer to rapidly generate code that can later be tweaked.  So let's consider a situation where you want to allow users to save, view, edit and destroy messages persistently.  In the webdev world, obviously this will involve... 

- A table in a database
- A model for interacting with the data in a fun OO manor
- A controller for sending model instances and misc. data to the views
- A view for users to browse to with their webdev stuff


The below command will generate all of the files for our app in one fell swoop.

```
$  rails generate scaffold Message message:text
```

Command Breakdown
- `rails generate` This tells rails, ok, let's get to generating some kind of thing...
- `scaffold` is the type of generator we're using... we can also use model, view, controller, or migration, but scaffold will generate all of them at the same time which is convenient.
- `Message` This is the name for our `Model`.  We'll use commands like `Message.count` in our code to count the records of Messages in our database.
- `message:text` this command makes a database column in our `messages` table (created by that name automatically via the command) and set's the data type of the column to text.  


##### Files created

- `app/models/message.rb`
- `config/routes.rb << "resources :messages"`
- `app/controllers/messages_controller.rb`
- `app/views/messages/*`

Ask me about these.  

##### Database Layout

My favorite part of programming is organizing logical associations.  When I learned how to create arrays within objects, it was pretty cool.  Collections were pretty awesome too.  I'm speaking of implementations like...

```
me = Warrior.new(name: "TheNotary")

me.inventory << Item.new(name: 'Potion')
me.inventory << Item.new(name: 'Magic Feather')

me.inventory[0] 
# => <Item: name: 'Potion'>
```

So being able to actually `save` objects that contain arrays like that, we would look to a database.  Conventional databases represent data in tables.  One record in the `warriors` table might represent me.  One record in the `items` table might represent a potion.  

```
=warriors table= 
id | name | hp | exp
13  'njax'  10   133

=items table=
id | warrior_id | name
10   13           'Potion'
11   13           'Magic Feather'

```

Notice how all the items that belong to me have my `warrior_id`?  That's all it takes to from the has_many/ belongs_to association.  

Ask me how to implement this in the models.  

Ask me how to implement this in the views with a form.  


###### Has_Many/ Through Tables

But perhaps we would instead use a through table to create representations of an item from the items table being in my inventory.  Other warriors might create references to them having that item in their inventory too.  See below, a has many through table (which is a little advanced).

```
=warriors table= 
id | name | hp | exp
13  'njax'  10   133


=items table=
id | name
10  'Potion'
11  'Magic Feather'

=inventory table=
warrior_id | item_id
13           10
13           11
```

