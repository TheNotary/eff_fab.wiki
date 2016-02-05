The majority of the frontend dev's time is spent coding up html, css, and js, so I'll start describing how that works.  

As a quick teaser:
* CSS:  `app/assets/stylesheets`
*  JS:  `app/assets/javascripts`
* IMG:  `public/images`


## CSS and the Asset Pipeline

`app/assets/stylesheets`

You can use any css transpilable language you want, just let me know and I'll rig the rails app up so it can be used.  I think `scss` is preferred by EFF's webdevs?


### No page specific CSS optimizing needed!

Ideally a rails app will work similarly to single page applications which have all the .css and .js data downloaded in one big hit.  Though this slightly (very slightly) degrades the initial visit to a web page, 
it massively (massively) improves the browsing experience for users as they navigate our app.  


### Manifest Files

The file `app/assets/stylesheets/application.css.scss` is a manifest file.  It's basically a file where you *link in* a whole bunch of other css partials to form the single .css file you want the user's browser to pull in.  It's syntax is really simple, though kind of odd because things that look like commented out code are actually declarations.  

(app/assets/javascripts/application.js)
```
// Below is how you import code from a single file relative to /app/assets/javascripts
//= require application/social-buttons

// The below code looks in a rails-assets gem included in Gemfile
//= require jquery

// Below imports all files in a directory
//= require_tree ./application
```

(app/assets/stylesheets/application.css.scss)
```
// reads all the partials in application/fonts/
@import "application/fonts";


/* The below line would pull in the fileupload-ui partion from a jquery asset 
*  installed via Gemfile
*= require jquery.fileupload-ui
*/
```

### Built-in Gulp

Transpiling takes place within what we call `The Asset Pipeline`.  It's basically like having gulp or compass built directly into the web framework.  So when the SysOp logs into the production server, they'll run a command (`rake assets:precompile`) and all the front end assets will be transpiled, minified, and concatenated into a single file.  
The interesting thing is that when the user browses our website, the assets will be suffixed with a sha1 hash.  
For example, the markup for `/` or a rails app might source a css file that looks like this:

```
<link href="/assets/application-42dd1c8027d742f7d8d020444bb2562e.css" media="all" rel="stylesheet" />
```

That makes it so browser's can never hold a cache that's invalid, because every time we change the assets, the index page will point to a different file name from anything it may have cached prior.  



