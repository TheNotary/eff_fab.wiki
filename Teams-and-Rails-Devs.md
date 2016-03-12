Discrete Roles:
- Fleshing out different view end points/ controllers/ adding to models as needed
- Doing Functionality like mailers
- Behavior/ Integration Tests
- Method Stub 'Mining'
- Styling (HTML must not be changed by ppl messing with the views!!!)
- Javascript Logic Building


Notes on FAB:

It's really hard to keep responsibilities separate between people.  For example:

- The frontend styling frequently will want to play around with the markup, possibly even changing partials
- The frontent javascript will in some cases need to hit ajax endpoints, thus require commits against an ajax controller (that's fine) but also against the models (a little more messy and merge conflict prone)
- And the backend is blocked until the frontend html is originally assembled by font end 'styling'.  

I guess concurrent tasks in early game can be to build markup while the database is devised.  Towards the end, it's kind of a mash of just random features.  

Also what's odd is the feeling that as a front end person, I'm the only one able to thoroughly conduct a walk through and sanity test the app and then build tickets when I notice failings in functionality.  Grrr... maybe a test writer would be helpful to clear this up.  I haven't done any functional test for the app, especially none hitting the javascript layer.  

