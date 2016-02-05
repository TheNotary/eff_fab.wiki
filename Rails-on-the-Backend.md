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

