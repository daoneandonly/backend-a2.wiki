# SCCS implementation
We've added SCCS to the project so we can easily write styling with all the benefits that come with it. For now we use nested styling and imported files.

## Nested styling
A big plus of SCCS compared to CSS is that we now can nest styles:

```scss
body{
  background-color: black; 
  h1 {
    color: white;
  }
}
```

and it will it compile to:

```css
body {
  background-color: black; 
}
body h1 {
    color: white;
}
```

## Imported styles
With SCSS we can also spread out our styling over multiple files. We use `index.scss` to import all files

* `main.scss` holds all styles that should be applied to all pages.
* `reset.scss` is a general style reset that is loaded in first.
* The folder pages hold styles for specific pages such as `home.scss`.

When specifying styles for a specific page we use a class at the top level of the page and nest everything in that.

## Implementation

To build SCCS to our used CSS we need to build it. I've chosen for the package `sass` to convert this. We can use the `--watch` command to keep looking for changes. These styles would be converted to CSS and sent the the folder `static/css/styles.css`, where our app can read it.

### Dev environment
To make life easier for the devs, I've added an additional package called `concurently`. With the use of our npm script `npm run dev`, it allows us to run the `sass --watch` and `nodemon` processes at the same time 🎉 .


## Sources
The Sass team (2021), [Sass Guide](https://sass-lang.com/guide) found at [https://sass-lang.com/guide](https://sass-lang.com/guide).

The Sass team (2021), [Sass Documentation](https://sass-lang.com/documentation) found at [https://sass-lang.com/documentation](https://sass-lang.com/documentation).

kimmobrunfeldt (2021), [Concurently NPM Page](https://www.npmjs.com/package/concurrently) found at [https://www.npmjs.com/package/concurrently](https://www.npmjs.com/package/concurrently).

