Easy rule is "Keep the css updated".

css you need is `app-ltr.css` `app-rtl.css` - clone them into your project, their order is important. Update clones if necessary. If you need to override some parts, use your own custom css file and add it after project files to take effect. 

Advanced rules:

- prefix `bs-` means it comes from Bootstrap, prefix `exp` means it is experimental and will maybe not work
- there are 3 folders with css in `assets`: `sass` is for compass to compile over Terminal. Write `compass watch` and everything is compiled. `stylesheets` is for compass the destination. No need to touch it. `css` is where we collect css: there are `components`, it means app specific pieces. `vendor` is for additional stylesheets and plugins stylesheets.

We write the css in [scss](http://sass-lang.com/) - this is a modern way to write css and needs to be compiled to css for browser to read.