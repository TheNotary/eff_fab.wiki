[DHH (rails core) on what rails means to him](http://www.youtube.com/watch?v=KJVTM7mE1Cc&t=10m5s)

Rails is a framework that allows fairly strong separation of duties.  You can hire 3 ppl essentially, of 3 separate skill sets to conduct the web development:

- An architect/ db analyst who supposedly lays out the landscape of the db (code is mostly in `db/migration/` but some in the models)
- A backend dev who codes the logic of the app (code is mostly in `app/models/`)
- A frontend dev who is in charge of the presentation.  (code in `app/assets`)

There's going to be overlap of course.  And often in practice, a full stack dev will just do everything (the db spot rarely takes much time,).  In our case, we might split up frontend work with backend, or just divide the logic stuff up and share the responsibility of styling as that it can sometimes be an unloved responsibility.  

* [Rails on the Backend](https://github.com/TheNotary/eff_fab/wiki/Rails-on-the-Backend)
* [Rails on the Frontend](https://github.com/TheNotary/eff_fab/wiki/Rails-on-the-Frontend)
* [Testing Rails](https://github.com/TheNotary/eff_fab/wiki/testing-rails)
* [Teams and Rails Devs](https://github.com/TheNotary/eff_fab/wiki/Teams-and-Rails-Devs)
* [Ruby Debug Cheatsheet](https://github.com/TheNotary/eff_fab/wiki/Ruby-Debug-Cheat-Sheet)

# Rails Cheatsheet


## (Basic) Important Folders/ file

- `db/migrate` holds the database definition
- `config/routes.rb` points a url to an controller+action
- `app/models` defines programming objects (as classes) for database records
- `app/controllers` initiates logic for URL routes and connects derrived data to the view
- `app/views` HTML markup (similar to php) is defined here

## (Basic) Code generators
- `rails generate controller MyController about_page`
- `rails generate model MyController`
- `rails generate migration MyController`
- `rails generate scaffold MyController message:text is_good:boolean high_score:integer`
- `rails destroy scaffold MyController`


## (Basic) ALL the Important Commands

- `rails server` Starts the webserver on port 3000
- `rails console` Boots app & gives a console to test code in or inspect database
- `rails db` Starts the database so you can run yucky SQL code manually if you'd want

#### Db Stuff
- `rake db:create` Creates the database (needed for Postgresql I think)
- `rake db:migrate` Runs any new database scripts against the database server
- `rake db:migrate:status` Shows what database migrations have and haven't been run
- `rake db:drop` Delete the whole database so you can start over


## (Advanced) All the important configuration zones

- `Gemfile` Specify the 3rd party dependencies used in the app here
- `config/database.yml` Define the database information here
- `config/environments/*.rb` 
- `config/initializers/*` 


## (Advanced) All the places for test files

- `Rakefile` Config file for setting up testing "rake tasks"
- `spec/spec_helper.rb` Rspec's unit test configuration file
- `spec/rails_helper.rb` Another rspec config file
- `spec/factories/*.rb` Factory/ Fixture definitions for easily generating mock test data
- `features/env.rb` Cucumber's configuration file
- `features/**/*` Cucumber's functional test locations

## Production Deployment Commands

- `RAILS_ENV=production rake assets:recompile`
- `RAILS_ENV=production rake db:migrate`
- `sudo service nginx restart`