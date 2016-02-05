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

