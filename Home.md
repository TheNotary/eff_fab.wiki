[DHH (rails core) on what rails means to him](http://www.youtube.com/watch?v=KJVTM7mE1Cc&t=10m5s)

Rails is a framework that allows fairly strong separation of duties.  You can hire 3 ppl essentially, of 3 separate skill sets to conduct the web development:

- An architect/ db analyst who supposedly lays out the landscape of the db (code is mostly in `db/migration/` but some in the models)
- A backend dev who codes the logic of the app (code is mostly in `app/models/`)
- A frontend dev who is in charge of the presentation.  (code in `app/assets`)

There's going to be overlap of course.  And often in practice, a full stack dev will just do everything (the db spot rarely takes much time,).  In our case, we might split up frontend work with backend, or just divide the logic stuff up and share the responsibility of styling as that it can sometimes be an unloved responsibility.  

* [Rails on the Backend](https://github.com/TheNotary/eff_fab/wiki/Rails-on-the-Backend)
* [Rails on the Frontend](https://github.com/TheNotary/eff_fab/wiki/Rails-on-the-Frontend)




## Important Folders/ file

- `db/migrate` holds the database definition
- `config/routes.rb` points a url to an controller+action
- `app/models` defines programming objects (as classes) for database records
- `app/controllers` initiates logic for URL routes and connects derrived data to the view
- `app/views` HTML markup (similar to php) is defined here


