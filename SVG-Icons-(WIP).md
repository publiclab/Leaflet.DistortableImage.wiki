## For Contributors or Developers Using our Package

`Leaflet.DistortableImage` uses SVG images for its icons. 

## Why?

SVG is winning the race when it comes to graphics that scale on the web. This asset type is much more powerful than its alternatives (png, icon fonts, CDNs) both for editing and customizing icons, and for rendering  performance. You're welcome to [read more](https://web-crunch.com/should-i-use-svg-icon-fonts-or-images/) on the comparison between these asset types as a primer for the rest of this wiki. 

You can find all the icons we use stored locally as individual `.svg` files in the `assets/icons/` directory. Our icon selections aren't limited to any specific libraries because we don't need to load in entire icon libraries or collections. That being said, most of our icons are from Google's [Material Design Library](https://material.io/tools/icons/?style=baseline), so contributors should prefer it for easy styling consistency. (But don't limit yourself. Some other free favorites with similar styling are: [Vaadin Icons](https://vaadin.com/components/vaadin-icons), [Jam Icons](https://jam-icons.com/), [Dash Icons](https://developer.wordpress.org/resource/dashicons/#buddicons-community)).

### Working with SVG

4 Logical Parts - Exporting, Compressing, Compiling, Embedding

** Note: unless you are making changes to icons, you don't need to worrying about any of the configuration information below. We have configured Grunt to handle all of that for you. The only part you may find useful to understand is Embedding. 

1) **Exporting the SVG:**

If you simply download an icon as SVG and drag and drop it into your code editor, you will see the underlying SVG code. This code renders your icon. This works fine, but this code is most likely not optimized for web use. To keep your SVGs as small as possible you effectively want to remove anything unnecessary. The most well known and best (at least I think so) tool to post process SVGs is **SVGO**.

1.1) **Optimizing for the Web:**

SVGO is available as an [NPM package](https://github.com/svg/svgo) and on that same page, there is a list of several [other ways to use SVGO](https://github.com/svg/svgo#other-ways-to-use-svgo)

I find it simplest to use an external application for the optimization so our library does not have any built in SVGO support.
  - I use **Sketch** with the [`SVGO Compressor Plugin`](https://www.sketch.com/extensions/plugins/svgo-compressor/). 
  - **Inkspace** is another vector-based editor and this one is free! You can use the [`inkscape-svgo`](https://github.com/konsumer/inkscape-svgo) plugin with it
 
Feel free to use whatever solution you like best!

**Tip**: The Material Design Library has already optimized files for its icons on its [Github Repository](https://github.com/google/material-design-icons). You can skip over this SVGO process if you pull an icon from their `material-design-icons/*/svg/production/` folder. (Either save the icon and drag it into our `icon` folder or click `Raw` for the svg code.
- You can check out the content of these files and the ones currently in the `icon` folder to get an understanding of what attributes we want to keep.

2) **Compiling the SVG**

This is the part where we create an **SVG Sprite**. Once your SVG is in the `icons` folder, all you have to do is run `$ grunt` to recompile. We configured Grunt to handle all the sprite configurations for us using the [`grunt-svg-sprite`](https://github.com/jkphl/grunt-svg-sprite) plugin. Grunt will grab every `*.svg` in the `icons` folder, compile them and output them into the generated folder `/assets/symbol/` in a sprite sheet `sprite.symbol.svg`.

There are several types of svg sprites and, respectively, several ways to work with the SVG in that sheet. The recommended material design way to have a sprite sheet is to create a single SVG file with the subset of icons needed for the project compiled as `<symbols>`. 

We configured `grunt-svg-sprite` do just this. 

The `<symbol>` format is the **inline SVG** technique, which is typically superior to the other techniques (svg as `<img>`, svg as `background-image`). If you didn't visit [this blog post](https://web-crunch.com/should-i-use-svg-icon-fonts-or-images/) linked earlier for a comparison of asset types, you may want to visit it now for a comparison of the various techniques for using SVG. 


We also configured it to output an example HTML file `sprite.symbol.html` in the `/assets/symbol/` folder that corresponds with the `sprite.symbol.svg` file. This file has no functionality, but serves as a nice overview of all the compiled SVGs and how to use them. 

Inside this file you will find basically an example of a formatted version of our compiled sprite sheet file so you can see it nicely:

- Each icon is a `<symbol>` with its `id` attribute set to the name of the folder its stored in--file name. This ID will be useful when we bring up CSS styling later. The entire collection is wrapped in an `<svg>` container element

```
<svg width="0" height="0" style="position:absolute">
	<symbol viewBox="0 0 18 18" id="icons--border_clear" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M5.25 3.75h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm3-3h1.5v-1.5h-1.5v1.5zm0 3h1.5v-1.5h-1.5v1.5zm-6 0h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm6 6h1.5v-1.5h-1.5v1.5zm6 3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm0-9h1.5v-1.5h-1.5v1.5zm-6 0h1.5v-1.5h-1.5v1.5zm6-4.5v1.5h1.5v-1.5h-1.5zm-6 1.5h1.5v-1.5h-1.5v1.5zm3 12h1.5v-1.5h-1.5v1.5zm0-6h1.5v-1.5h-1.5v1.5zm0-6h1.5v-1.5h-1.5v1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--border_outer" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M9.75 5.25h-1.5v1.5h1.5v-1.5zm0 3h-1.5v1.5h1.5v-1.5zm3 0h-1.5v1.5h1.5v-1.5zm-10.5-6v13.5h13.5V2.25H2.25zm12 12H3.75V3.75h10.5v10.5zm-4.5-3h-1.5v1.5h1.5v-1.5zm-3-3h-1.5v1.5h1.5v-1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--crop_rotate" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M5.603 16.117C3.15 14.947 1.394 12.57 1.125 9.75H0C.383 14.37 4.245 18 8.963 18c.172 0 .33-.015.495-.023L6.6 15.113l-.997 1.005zM9.037 0c-.172 0-.33.015-.495.03L11.4 2.888l.998-.998a7.876 7.876 0 0 1 4.477 6.36H18C17.617 3.63 13.755 0 9.037 0zM12 10.5h1.5V6A1.5 1.5 0 0 0 12 4.5H7.5V6H12v4.5zM6 12V3H4.5v1.5H3V6h1.5v6A1.5 1.5 0 0 0 6 13.5h6V15h1.5v-1.5H15V12H6z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--delete_forever" xmlns="http://www.w3.org/2000/svg"><path fill="#c10d0d" d="M4.5 14.25c0 .825.675 1.5 1.5 1.5h6c.825 0 1.5-.675 1.5-1.5v-9h-9v9zm1.845-5.34l1.058-1.058L9 9.443l1.59-1.59 1.058 1.058-1.59 1.59 1.59 1.59-1.058 1.058L9 11.558l-1.59 1.59-1.058-1.058 1.59-1.59-1.597-1.59zM11.625 3l-.75-.75h-3.75l-.75.75H3.75v1.5h10.5V3h-2.625z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--explore" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M9 1.5C4.86 1.5 1.5 4.86 1.5 9c0 4.14 3.36 7.5 7.5 7.5 4.14 0 7.5-3.36 7.5-7.5 0-4.14-3.36-7.5-7.5-7.5zM9 15c-3.308 0-6-2.693-6-6 0-3.308 2.692-6 6-6 3.307 0 6 2.692 6 6 0 3.307-2.693 6-6 6zm-4.125-1.875l5.633-2.617 2.617-5.633-5.633 2.617-2.617 5.633zM9 8.175c.457 0 .825.367.825.825A.823.823 0 0 1 9 9.825.823.823 0 0 1 8.175 9c0-.457.367-.825.825-.825z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--flip_to_back" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M6.75 5.25h-1.5v1.5h1.5v-1.5zm0 3h-1.5v1.5h1.5v-1.5zm0-6a1.5 1.5 0 0 0-1.5 1.5h1.5v-1.5zm3 9h-1.5v1.5h1.5v-1.5zm4.5-9v1.5h1.5c0-.825-.675-1.5-1.5-1.5zm-4.5 0h-1.5v1.5h1.5v-1.5zm-3 10.5v-1.5h-1.5a1.5 1.5 0 0 0 1.5 1.5zm7.5-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0 6c.825 0 1.5-.675 1.5-1.5h-1.5v1.5zm-10.5-7.5h-1.5v9a1.5 1.5 0 0 0 1.5 1.5h9v-1.5h-9v-9zm7.5-1.5h1.5v-1.5h-1.5v1.5zm0 9h1.5v-1.5h-1.5v1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--flip_to_front" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M2.25 9.75h1.5v-1.5h-1.5v1.5zm0 3h1.5v-1.5h-1.5v1.5zm1.5 3v-1.5h-1.5a1.5 1.5 0 0 0 1.5 1.5zm-1.5-9h1.5v-1.5h-1.5v1.5zm9 9h1.5v-1.5h-1.5v1.5zm3-13.5h-7.5a1.5 1.5 0 0 0-1.5 1.5v7.5a1.5 1.5 0 0 0 1.5 1.5h7.5c.825 0 1.5-.675 1.5-1.5v-7.5c0-.825-.675-1.5-1.5-1.5zm0 9h-7.5v-7.5h7.5v7.5zm-6 4.5h1.5v-1.5h-1.5v1.5zm-3 0h1.5v-1.5h-1.5v1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--get_app" xmlns="http://www.w3.org/2000/svg"><path fill="#058dc4" d="M14.662 6.95h-3.15v-4.5H6.787v4.5h-3.15L9.15 12.2l5.512-5.25zM3.637 13.7v1.5h11.025v-1.5H3.637z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--lock" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M13.5 6h-.75V4.5C12.75 2.43 11.07.75 9 .75 6.93.75 5.25 2.43 5.25 4.5V6H4.5C3.675 6 3 6.675 3 7.5V15c0 .825.675 1.5 1.5 1.5h9c.825 0 1.5-.675 1.5-1.5V7.5c0-.825-.675-1.5-1.5-1.5zM6.75 4.5A2.247 2.247 0 0 1 9 2.25a2.247 2.247 0 0 1 2.25 2.25V6h-4.5V4.5zM13.5 15h-9V7.5h9V15zM9 12.75c.825 0 1.5-.675 1.5-1.5s-.675-1.5-1.5-1.5-1.5.675-1.5 1.5.675 1.5 1.5 1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--opacity" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M13.245 6L9 1.763 4.755 6A6.015 6.015 0 0 0 3 10.23c0 1.5.585 3.082 1.755 4.252a5.993 5.993 0 0 0 8.49 0A6.066 6.066 0 0 0 15 10.23c0-1.5-.585-3.06-1.755-4.23zM4.5 10.5c.008-1.5.465-2.453 1.32-3.3L9 3.952l3.18 3.285c.855.84 1.313 1.763 1.32 3.263h-9z"/></symbol>
	<symbol viewBox="0 0 14 18" id="icons--opacity-empty" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" stroke="#0078A8" stroke-width="1.7" d="M10.708 6.25A5.113 5.113 0 0 1 12.2 9.846c0 1.275-.497 2.62-1.492 3.614a5.094 5.094 0 0 1-7.216 0A5.156 5.156 0 0 1 2 9.846c0-1.275.497-2.601 1.492-3.596L7.1 2.648l3.608 3.602zm0 0L7.1 2.648 3.492 6.25A5.113 5.113 0 0 0 2 9.846c0 1.275.497 2.62 1.492 3.614a5.094 5.094 0 0 0 7.216 0A5.156 5.156 0 0 0 12.2 9.846a5.113 5.113 0 0 0-1.492-3.596z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--restore" xmlns="http://www.w3.org/2000/svg"><path fill="#058dc4" d="M15.67 3.839a.295.295 0 0 0-.22.103l-5.116 3.249V4.179a.342.342 0 0 0-.193-.315.29.29 0 0 0-.338.078L3.806 7.751v-4.63h-.002l.002-.022c0-.277-.204-.502-.456-.502h-.873V2.6c-.253 0-.457.225-.457.503l.002.026v10.883h.005c.021.257.217.454.452.455l.016-.002h.822c.013.001.025.004.038.004.252 0 .457-.225.457-.502 0-.023-.003-.046-.006-.068V9.318l6.001 3.811a.288.288 0 0 0 .332.074.34.34 0 0 0 .194-.306V9.878l5.12 3.252a.288.288 0 0 0 .332.073.34.34 0 0 0 .194-.306V4.18a.358.358 0 0 0-.09-.24.296.296 0 0 0-.218-.1z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--transform" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M16.5 13.5V12H6V3h1.5L5.25.75 3 3h1.5v1.5h-3V6h3v6c0 .825.675 1.5 1.5 1.5h6V15h-1.5l2.25 2.25L15 15h-1.5v-1.5h3zM7.5 6H12v4.5h1.5V6c0-.825-.675-1.5-1.5-1.5H7.5V6z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--unlock" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M13.5 6h-.75V4.5C12.75 2.43 11.07.75 9 .75 6.93.75 5.25 2.43 5.25 4.5h1.5A2.247 2.247 0 0 1 9 2.25a2.247 2.247 0 0 1 2.25 2.25V6H4.5C3.675 6 3 6.675 3 7.5V15c0 .825.675 1.5 1.5 1.5h9c.825 0 1.5-.675 1.5-1.5V7.5c0-.825-.675-1.5-1.5-1.5zm0 9h-9V7.5h9V15zM9 12.75c.825 0 1.5-.675 1.5-1.5s-.675-1.5-1.5-1.5-1.5.675-1.5 1.5.675 1.5 1.5 1.5z"/></symbol>
</svg>
```

3) **Embedding the SVG**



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


