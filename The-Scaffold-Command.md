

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