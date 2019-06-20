## Optimizing for the Web
If you simply download an icon as SVG and drag and drop it into your code editor, you will see the underlying SVG code. This code renders your icon, but is most likely not optimized for web use. To keep your SVGs as small as possible you effectively want to remove anything unnecessary. The most well known and best (at least I think so) tool to post process SVGs is **SVGO**.

SVGO is available as an [NPM package](https://github.com/svg/svgo) and on that same page, there is a list of several [other ways to use SVGO](https://github.com/svg/svgo#other-ways-to-use-svgo)

I find it simplest to use an external application for the optimization, so our library does not have any built in SVGO support.
  - I use **Sketch** with the [`SVGO Compressor Plugin`](https://www.sketch.com/extensions/plugins/svgo-compressor/). 
  - **Inkspace** is another vector-based editor and this one is free! You can use the [`inkscape-svgo`](https://github.com/konsumer/inkscape-svgo) plugin with it
 
Feel free to use whatever solution you like best!

<hr>

**Tip**: The Material Design Library has already optimized files for its icons on its [Github Repository](https://github.com/google/material-design-icons). You can skip over this SVGO process if you pull an icon from their `material-design-icons/*/svg/production/` folder. (Either save the icon and drag it into our `icon` folder or click `Raw` for the svg code).
- You can check out the content of these files and the ones currently in the `icon` folder to get an understanding of what attributes we want to keep.
