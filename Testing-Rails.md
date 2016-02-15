The rails community agreed that rspec is the gem to use for unit testing your application.  I don't know how to structure a tutorial to explain testing.  

#### What do you need to test?

Every method you define in your models should have at least one test.  It should be written at about the time you decide it should exist.  

Don't write controller tests, write integration tests instead.  They're getting rid of controller tests in rails 5 anyway.  

Integration tests should be written for creating, deleting, viewing and updating resources.  If your functionality is expected to change based on whether you're logged in or not, you should test the logged in condition too.  

