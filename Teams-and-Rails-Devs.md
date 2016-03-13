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

# My Timeline of FAB 

[Infrastructure Ticket](https://redmine.eff.org/issues/8024)

### Feb 8 - 12 (10% on FAB specifically)

- I wrote/ researched to develop a vagrant script to allow others to work on rails projects easily
- Did 'overviews' of really technical stuff, must have been with Squiggy?
- Much time was borrowed by actioncenter research
- MEETING:  Second meeting was at 2pm 2/12, in the bubble (Hugh, Vivian, Barak, Squiggy, Rob) [notes](https://etherpad.eff.org/p/R9SRzU8ver)
- I think Vivian signed on at this point or in the prior week?

### Feb 15 - 19 (70ish % invested)

- I wrote "Almost done teaching rails" which must have been the syllabus I wrote on my eff_fab fork's wiki
- Figured out problem with nested resources in EFF_FAB, this cost most of a day if I recall... such a stupid stumbling point on my part =(
- Some time was borrowed by actioncenter, but not much.  
- My teaching slowed down here a lot more, I needed to plan ahead better because it turned into me debugging things that I didn't fully understand myself.
- I think I lost Squiggy mid week here to N&P
- MEETING: 2/17 (Max, Hugh, Vivian, Barak, Squiggy, Rob) [notes](https://etherpad.eff.org/p/R9SRzU8ver)

### Feb 22 - Feb 26 (40% invested)

- Did FAB frontend
- Paired with Starchy on server stuff
- I think I lost Squiggy mid week here to N&P
- MEETING: 2/24  Really short one I think, scheduled too soon possibly

### Feb 29 - Mar 4 (20%)

- Gained frontend insights from Tribby
- Got some frontend work done on FAB
- I said I did "lots of little things" implying I wasn't on FAB so much??

### Mar 7 - Mar 11 (95%)

- TEAM WEBDEV SPRINT IN BUBBLE FOR FAB (mon, tues,wed)!
- Working w/ Tribby on applying deisgn to rails
- Lots of FAB soloing



