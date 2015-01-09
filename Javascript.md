We use classes for design. Id-s are for javascript or testing. We don't mix design classes with javascript classes. If you have to use class for javascript, add prefix `js-`. It is ok to use many classes on one tag.

We use jquery. For every specific component there is a separate file. Combining and minify will follow in production. 

For templating we use [Handlebars js](http://handlebarsjs.com/). Data is represented in json via handlebars templates.

The file structure means separate catalogues for app js and vendor js. Similar to scss we serve small meaningful component-based files in app catalogue what are included in `includes/javascript.html`. 