When you first pull down a rails app, you'll need to run a couple of commands before you can actually start the server.  

## Start up Steps

1)  Create the database

```
$  rake db:migrate
```

That command will just bring up the SQLite database and create any tables and collumns that have been specified by the db person.  Physically, it will create db/sqlite-dev.sql or something like that.  You can mostly ignore that stuff unless you're super curious :)

2)  Start the Server

```
$  rails s
```

That will start the server.  It's a new default in rails 4.2 to prevent accessing the server from anywhere other than localhost, which makes accessing the server a pain if you're using vagrant.  As a rails specialist and a skilled linux user, I always boot my rails projects from my local machine.  But those unfamiliar with their system package manager, may wish to apply a workaround to make `rails s` allow remote access.  

At this point, you should be able to navigate to http://127.0.0.1:3000 and see the web server running on port 3000.  


## Step Through How Rails Serves a Page

So now we'll go over exactly how a page is displayed to the user.  Let's take a look at the roor ('/') page.  The first thing rails does when you request '/' is look for it in the `config/routes.rb` file.  The root directory definition is sadly a special case, which may look something like this:

```
  root to: 'visitors#index'
```

The above line of code will redirect root to the controller named `visitors` and the action defined within that controller named `index`.  In otherwords, it looks for the `index` function defined in `app/controllers/visitors_controller.rb`.  After it checks for the controller definition (actually defining the index action is optional), rails will then look in the `app/views/visitors/index.html.erb` file.  This file contains the html markup.  It ends in an `erb` because it actually allows you to write code within the markup file, in a manor very similar to PHP (but better).  

For routes other than the '/' special case, for instance, a route definition for the action `example.com/snakes` may look like:

```
  get "snakes", to: "snakes#why_did_it_have_to_be_snakes"
```

And so the `snakes_controller.rb` file would be looked up, and eventually the `why_did_it_have_to_be_snakes.html.erb` file would be processed and send the markup to the user's browser.  

So if you really needed to create a new page within a rails app, you could create/ append to the below template of files knowing the information I articulated above:

* `config/routes.rb`
* `app/controllers/FOO_controller.rb`
* `app/views/FOO/BAR.html.erb`