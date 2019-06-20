## For Contributors or Developers Using our Package

`Leaflet.DistortableImage` uses SVG images for its icons. 

We follow the [Material Design specifications](https://google.github.io/material-design-icons/) for using their icons, specifically the part referencing SVGs, which links to a [documentation page](https://github.com/google/material-design-icons/tree/master/sprites) in their repository for creative SVG Sprites. 

This guide follows their suggestions and serves as a supplement, providing easy step by step instructions to use their icons.

**Note**: unless you are making changes to icons, you don't need to worrying about any of the configuration information below. We have configured Grunt to handle all of that for you. The only part you may find useful to understand is Embedding, which will explain how to use the compiled `<svg>` output in your html documents.

## Why?

SVG is winning the race when it comes to graphics that scale on the web. This asset type is much more powerful than its alternatives (png, icon fonts, CDNs) both for editing and customizing icons, and for rendering  performance. You're welcome to [read more](https://web-crunch.com/should-i-use-svg-icon-fonts-or-images/) on the comparison between these asset types as a primer for the rest of this wiki. 

You can find all the icons we use stored locally as individual `.svg` files in the `assets/icons/` directory. 

## Working with SVG

1) **Exporting the icons**

The collection of Material Design icons can be found at [https://material.io/tools/icons/?style=baseline](https://material.io/tools/icons/?style=baseline) and on their [Github repository](https://github.com/google/material-design-icons).

To use an icon, simply download it as SVG from their website or grab the corresponding SVG file from the `production` folder if you're using their Github repository. Presently, we keep our toolbar icons at 20px, so you should download the 24px version at 48dp. (You will find the options for this easily).

Once you have the file, drag it into our `icons` directory.

2) **Compiling the SVG** - `<symbol>`

This is the part where we create an **SVG Sprite**. 

The recommended material design way to have a sprite sheet is to create a single SVG file with the subset of icons needed for the project compiled as `<symbol>`s. 

We configured Grunt to do just this using the [`grunt-svg-sprite`](https://github.com/jkphl/grunt-svg-sprite) plugin. Grunt will grab every `*.svg` in the `icons` folder, compile them and output them into the generated folder `/assets/symbol/` in a sprite sheet `sprite.symbol.svg`.

Once your SVG is in the `icons` folder, all you have to do to recompile is run: 
```Bash
$ grunt
```
We configured Grunt to also output an example HTML file `sprite.symbol.html` in the `/assets/symbol/` folder that corresponds with the `sprite.symbol.svg` file. This file has no functionality, but serves as a nice overview of all the compiled SVGs and how to use them. 

Inside this file you will find a formatted version of our compiled sprite sheet file so you can see it nicely:

- Each icon is a `<symbol>` with its `id` attribute composed by combining the svg's parent directory and its own file name (excluding extension). This ID will be useful when we bring up CSS styling later. The entire collection is wrapped in an `<svg>` container element

```SVG
<!-- I cut out half the symbols for the purpose of this example -->
<svg width="0" height="0" style="position:absolute">
        <!-- id="<parent_dir_name>--<file_basename>" -->
	<symbol viewBox="0 0 18 18" id="icons--border_clear" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M5.25 3.75h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm3-3h1.5v-1.5h-1.5v1.5zm0 3h1.5v-1.5h-1.5v1.5zm-6 0h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm6 6h1.5v-1.5h-1.5v1.5zm6 3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0 6h1.5v-1.5h-1.5v1.5zm0-9h1.5v-1.5h-1.5v1.5zm-6 0h1.5v-1.5h-1.5v1.5zm6-4.5v1.5h1.5v-1.5h-1.5zm-6 1.5h1.5v-1.5h-1.5v1.5zm3 12h1.5v-1.5h-1.5v1.5zm0-6h1.5v-1.5h-1.5v1.5zm0-6h1.5v-1.5h-1.5v1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--border_outer" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M9.75 5.25h-1.5v1.5h1.5v-1.5zm0 3h-1.5v1.5h1.5v-1.5zm3 0h-1.5v1.5h1.5v-1.5zm-10.5-6v13.5h13.5V2.25H2.25zm12 12H3.75V3.75h10.5v10.5zm-4.5-3h-1.5v1.5h1.5v-1.5zm-3-3h-1.5v1.5h1.5v-1.5z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--crop_rotate" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M5.603 16.117C3.15 14.947 1.394 12.57 1.125 9.75H0C.383 14.37 4.245 18 8.963 18c.172 0 .33-.015.495-.023L6.6 15.113l-.997 1.005zM9.037 0c-.172 0-.33.015-.495.03L11.4 2.888l.998-.998a7.876 7.876 0 0 1 4.477 6.36H18C17.617 3.63 13.755 0 9.037 0zM12 10.5h1.5V6A1.5 1.5 0 0 0 12 4.5H7.5V6H12v4.5zM6 12V3H4.5v1.5H3V6h1.5v6A1.5 1.5 0 0 0 6 13.5h6V15h1.5v-1.5H15V12H6z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--delete_forever" xmlns="http://www.w3.org/2000/svg"><path fill="#c10d0d" d="M4.5 14.25c0 .825.675 1.5 1.5 1.5h6c.825 0 1.5-.675 1.5-1.5v-9h-9v9zm1.845-5.34l1.058-1.058L9 9.443l1.59-1.59 1.058 1.058-1.59 1.59 1.59 1.59-1.058 1.058L9 11.558l-1.59 1.59-1.058-1.058 1.59-1.59-1.597-1.59zM11.625 3l-.75-.75h-3.75l-.75.75H3.75v1.5h10.5V3h-2.625z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--explore" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M9 1.5C4.86 1.5 1.5 4.86 1.5 9c0 4.14 3.36 7.5 7.5 7.5 4.14 0 7.5-3.36 7.5-7.5 0-4.14-3.36-7.5-7.5-7.5zM9 15c-3.308 0-6-2.693-6-6 0-3.308 2.692-6 6-6 3.307 0 6 2.692 6 6 0 3.307-2.693 6-6 6zm-4.125-1.875l5.633-2.617 2.617-5.633-5.633 2.617-2.617 5.633zM9 8.175c.457 0 .825.367.825.825A.823.823 0 0 1 9 9.825.823.823 0 0 1 8.175 9c0-.457.367-.825.825-.825z"/></symbol>
	<symbol viewBox="0 0 18 18" id="icons--flip_to_back" xmlns="http://www.w3.org/2000/svg"><path fill="#0078A8" d="M6.75 5.25h-1.5v1.5h1.5v-1.5zm0 3h-1.5v1.5h1.5v-1.5zm0-6a1.5 1.5 0 0 0-1.5 1.5h1.5v-1.5zm3 9h-1.5v1.5h1.5v-1.5zm4.5-9v1.5h1.5c0-.825-.675-1.5-1.5-1.5zm-4.5 0h-1.5v1.5h1.5v-1.5zm-3 10.5v-1.5h-1.5a1.5 1.5 0 0 0 1.5 1.5zm7.5-3h1.5v-1.5h-1.5v1.5zm0-3h1.5v-1.5h-1.5v1.5zm0 6c.825 0 1.5-.675 1.5-1.5h-1.5v1.5zm-10.5-7.5h-1.5v9a1.5 1.5 0 0 0 1.5 1.5h9v-1.5h-9v-9zm7.5-1.5h1.5v-1.5h-1.5v1.5zm0 9h1.5v-1.5h-1.5v1.5z"/></symbol>
</svg>
```

3) `<use>`

Further down in `sprite.symbol.svg` you will find HTML using `<svg>` and `<use`> blocks. This is the code that renders the icon by referencing the corresponding **fragment identifier** (id) from the `<symbol>` tag for it.

For ex: to render the first `<symbol>` above (border-clear icon): we would only need as little as:

```SVG
<svg class="svg-icons--border_clear-dims">
  <!-- the # we are using is called a fragment id (was the `id` attribute in the corresponding `<symbol>`) -->
  <use xlink:href="#icons--border_clear"></use>
</svg>
```

The examples given here assume that you are using your svg as an **embedded sprite sheet**, ie. you pulled the collection of `<symbol>` tags out into your HTML file and reference them with the `<use>` tag in that very same file.

Since we use our svgs to dynamically create icons when creating a toolbar in JavaScript (see `src/edit/DistortableImage.EditToolbar.js`), we won't be embedding them in this way. Instead, we will reference our `sprite.symbol.svg` (simply referred to as using a regular **external sprite sheet**) in the `xlink:href` attribute with a relative path. 

For example, `<use>`ing the same icon in `src/edit/DistortableImage.EditToolbar.js` looks like this:

```
<svg>
  <use xlink:href="../assets/icons/symbol/sprite.symbol.svg#icons--border_clear"></use>';
</svg>
```

----
**Icon Selection**

Our icon selections aren't limited to any specific libraries because we don't need to load in entire icon libraries or collections. That being said, most of our icons are from Google's [Material Design Library](https://material.io/tools/icons/?style=baseline), so contributors should prefer it for easy styling consistency, and to not concern themselves over file compression (the files Material Design Provides are already compressed).

But don't limit yourself. You can use any libraries you'd like, but you may have to handle the extra step of file compression using **SVGO**. Some other free favorites with similar styling are: [Vaadin Icons](https://vaadin.com/components/vaadin-icons), [Jam Icons](https://jam-icons.com/), [Dash Icons](https://developer.wordpress.org/resource/dashicons/#buddicons-community)).




## Working with SVG

4-ish Logical Parts - **Exporting, Compressing, Compiling, Referencing**
***

### 1) **Exporting the SVG:**

If you simply download an icon as SVG and drag and drop it into your code editor, you will see the underlying SVG code. This code renders your icon. This works fine, but this code is most likely not optimized for web use. To keep your SVGs as small as possible you effectively want to remove anything unnecessary. The most well known and best (at least I think so) tool to post process SVGs is **SVGO**.

1.1) **Optimizing for the Web (Compressing):**

SVGO is available as an [NPM package](https://github.com/svg/svgo) and on that same page, there is a list of several [other ways to use SVGO](https://github.com/svg/svgo#other-ways-to-use-svgo)

I find it simplest to use an external application for the optimization so our library does not have any built in SVGO support.
  - I use **Sketch** with the [`SVGO Compressor Plugin`](https://www.sketch.com/extensions/plugins/svgo-compressor/). 
  - **Inkspace** is another vector-based editor and this one is free! You can use the [`inkscape-svgo`](https://github.com/konsumer/inkscape-svgo) plugin with it
 
Feel free to use whatever solution you like best!

**Tip**: The Material Design Library has already optimized files for its icons on its [Github Repository](https://github.com/google/material-design-icons). You can skip over this SVGO process if you pull an icon from their `material-design-icons/*/svg/production/` folder. (Either save the icon and drag it into our `icon` folder or click `Raw` for the svg code.
- You can check out the content of these files and the ones currently in the `icon` folder to get an understanding of what attributes we want to keep.


2.1) **`<symbol>` and inline SVG**

The `<symbol>` format is the **inline SVG** technique, which is typically superior to the other techniques (svg as `<img>`, svg as `background-image`). If you didn't visit [this blog post](https://web-crunch.com/should-i-use-svg-icon-fonts-or-images/) linked earlier for a comparison of asset types, you may want to visit it now for a comparison of the various techniques for using SVG. 

We configured Grunt to also output an example HTML file `sprite.symbol.html` in the `/assets/symbol/` folder that corresponds with the `sprite.symbol.svg` file. This file has no functionality, but serves as a nice overview of all the compiled SVGs and how to use them. 



### 3) **Referencing the SVG - `<use>`**

There are two methods of using the generated sprite in conjunction with inline SVG:

A) **Embedded svg sprite**

We could embed the above `<svg>` code block into out HTML file, at the beginning of `<body>`.

To reference an icon from an embedded svg sprite, we use `<use`> with a reference to that icons **fragment identifier** (id)
For example, to render the first `<symbol>` above (border-clear icon): we would only need as little as:

```SVG
<!-- this ex can also be found in the example HTML file referenced earlier -->
<svg class="svg-icons--border_clear-dims">
  <!-- the # we are using is called a fragment id (was the `id` attribute in the corresponding `<symbol>`) -->
  <use xlink:href="#icons--border_clear"></use>
</svg>
```

**note on the `xlink:href` attribute**: 

1) As of svg2 it is deprecated in favor of just `href`, but you should use it for now. On the date of this article (06/19/19) I have confirmed that if you remove the xlink part, your icons will not appear on the devices in the [Browser Support "danger zone"](#Browser-Support) even with the polyfill mentioned there.

B) **Regular External Sprite**

It wouldn't make sense for us to maintain our svgs embedded in our HTML file because we use them to dynamically create icons when creating a toolbar in JavaScript (see `src/edit/DistortableImage.EditToolbar.js`).

## Browser Support

On the browser support front, the danger zones are IE 8 and down, Safari 5 and down, iOS 4.3 and down, and Android 2.3 and down. But if your policy is "the last two major versions" - you're looking at pretty much 100% support.

We implement support across the board using the `svgforeverybody` polyfill. 

To use it: 

1) Make sure `<meta http-equiv="X-UA-Compatible" content="IE=Edge"/>` is in your `<head>` with the other `<meta>` tags.

2) Make sure these 2 script tags are anywhere in your `<head>`
```
<script src="https://rawgit.com/jonathantneal/svg4everybody/master/dist/svg4everybody.js"></script>
<script>svg4everybody();</script>
```


