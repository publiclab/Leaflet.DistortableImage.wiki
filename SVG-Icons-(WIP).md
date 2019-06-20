## For Contributors or Developers interested in making changes to our current icon collection

`Leaflet.DistortableImage` uses SVG images for its icons. This asset type is much more powerful than its alternatives (png, icon fonts, CDNs) both for editing and customizing icons, and for rendering  performance. You can [read more](https://web-crunch.com/should-i-use-svg-icon-fonts-or-images/) about this if you need. 

You can find all the icons we use stored locally as individual `.svg` files in the `assets/icons/` directory. Our icon selections aren't limited to any specific libraries because we don't need to load in entire icon libraries or collections. That being said, most of our icons are from Google's [Material Design Library](https://material.io/tools/icons/?style=baseline), so contributors should prefer it for easy styling consistency. (But don't limit yourself. Some other free favorites with similar styling are: [Vaadin Icons](https://vaadin.com/components/vaadin-icons), [Jam Icons](https://jam-icons.com/), [Dash Icons](https://developer.wordpress.org/resource/dashicons/#buddicons-community)).

### Working with SVG

4 Logical Parts - Exporting, Compressing, Compiling, Embedding

** Note: unless you are making changes to icons, you don't need to worrying about any of the configuration information below. We have configured Grunt to handle all of that for you. The only part you may find useful to understand is Embedding. 

**Exporting the SVG:**

If you simply download an icon as SVG and drag and drop it into your code editor, you will see the underlying SVG code. This code renders your icon. This works fine, but this code is most likely not optimized for web use. To keep your SVGs as small as possible you effectively want to remove anything unnecessary. The most well known and best (at least I think so) tool to post process SVGs is **SVGO**.

**Optimizing for the Web:**

SVGO is available as an [NPM package](https://github.com/svg/svgo) and on that same page, there is a list of several [other ways to use SVGO](https://github.com/svg/svgo#other-ways-to-use-svgo)

I find it simplest to use an external application for the optimization so our library does not have any built in SVGO support.
  - I use **Sketch** with the [`SVGO Compressor Plugin`](https://www.sketch.com/extensions/plugins/svgo-compressor/). 
  - **Inkspace** is another vector-based editor and this one is free! You can use the [`inkscape-svgo`](https://github.com/konsumer/inkscape-svgo) plugin with it
 
Feel free to use whatever solution you like best!

**Tip**: The Material Design Library has already optimized files for its icons on its [Github Repository](https://github.com/google/material-design-icons). You can skip over this SVGO process if you pull an icon from their `material-design-icons/*/svg/production/` folder. (Either save the icon and drag it into our `icon` folder or click `Raw` for the svg code.
- You can check out the content of these files and the ones currently in the `icon` folder to get an understanding of what attributes we want to keep.

**Compiling the SVG**

This is the part where we create an **SVG Sprite**. Once your SVG is in the `icons` folder, all you have to do is run `$ grunt` to recompile. We configured Grunt to handle all the sprite configurations for us using the [`grunt-svg-sprite`](https://github.com/jkphl/grunt-svg-sprite) plugin. Grunt will grab every `*.svg` in the `icons` folder, compile them and output them into the generated folder `/assets/symbol/` in a sprite sheet `sprite.symbol.svg`. The format 

**Embedding the SVG**

With `grunt-svg-sprite` we also added a configuration that outputs an example HTML file `sprite.symbol.html` in the `/assets/symbol/ folder that corresponds with the `sprite.symbol.svg` file. This file has no functionality, it just serves as a nice example to see an overview of all the compiled SVGs and how to use them. 

## Browser Support

On the browser support front, the danger zones are IE 8 and down, Safari 5 and down, iOS 4.3 and down, and Android 2.3 and down. But if your policy is "the last two major versions" - you're looking at pretty much 100% support.

We implement support across the board using the `svgforeverybody` polyfill. 

To use it: 

1) Make sure `<meta http-equiv="X-UA-Compatible" content="IE=Edge"/>` is at the top of your `<head>` with the other `<meta>` tags.

2) Make sure these 2 script tags are anywhere in your `<head>`
```
<script src="https://rawgit.com/jonathantneal/svg4everybody/master/dist/svg4everybody.js"></script>
<script>svg4everybody();</script>
```


