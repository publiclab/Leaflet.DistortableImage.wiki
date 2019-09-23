# `singleclick`

## What you should know

We use the `singleclick` event in our `doubleClickLabels` and `doubleClickZoom` handlers so that when you `dblclick` on the map, the location labels can be toggled or the map zoomed, respectively, while the image stays selected.

- Both handlers listen for **map** `click` and use a `setTimeout` with a delay of 250ms that will fire a `singleclick` if the map was not clicked more than once during that time, otherwise a `dblclick`.
- The logic we want the handler to run is in that same handler class and runs on `dblclick`.
- Meanwhile, the `L.DistortableImageOverlay` and `L.DistortableCollection` classes listen for `singleclick` on the map instead of `click`.

## Tradeoffs
- Our motivation for using this is that having to re-select the image each time you double click to zoom or toggle the visibility of labels results in an inconvenient user experience.
- The tradeoff here is that the UI may appear less responsive, because on a regular map `click` the image won't deselect for 250ms. 
- 250ms is the best time span we found to balance this tradeoff: it is quick enough to not provide noticeable disruption on `click`, but not so fast that the user would have to `dblclick` extremely quickly as to not miss the timeout.

***

## Disabling `singleclick`

- Developers may have different preferences or be using this library for a scenario where this custom event is not necessary.
-`L.DistortableImageOverlay` and `L.DistortableCollection` already have preset logic to start listening for `click` when both `doubleClickLabels` and `doubleClickZoom` are `disabled`, because they are the only handlers that fire this event. 

```JS
// only one of these can be enabled at once so you'll never have to call both but just for example purposes
map.doubleClickLabels.disable();
map.doubleClickZoom.disable();
```
- Now when you `click` on the map you'll notice the image is deselected slightly faster (but label toggling and map zooming, of course, will be turned off.

## Writing your own `dblclick` handler with `singleclick`
- You'll find the logic of our current handlers, found in `src/mapmixins/DoubleClickLabels.js` and `src/mapmixins/DoubleClickZoom.js` easy to replicate.

**Here is the breakdown:**

### 1. **Extend our `L.Map.DoubleClickZoom`**

```JS
L.Map.MyDoubleClick = L.Map.DoubleClickZoom.extend({
});
```
- You'll immediately have the following listeners set on your handler:
```JS
  addHooks: function() {
    this._map.on({
      click: this._fireIfSingle,
      dblclick: this._onDoubleClick,
    }, this);
  },

  removeHooks: function() {
    this._map.off({
      click: this._fireIfSingle,
      dblclick: this._onDoubleClick,
    }, this);
  },
``` 
- and the `_fireIfSingle` method:

```JS
_fireIfSingle: function(e) {
    var map = this._map;
    var oe = e.originalEvent;

    // prevents deselection in case of box selector
    if (oe && oe.shiftKey) { return; }

    map._clicked += 1;
    this._map._clickTimeout = setTimeout(function() {
      if (map._clicked === 1) {
        map._clicked = 0;
        map.fire('singleclick', {type: 'singleclick'});
      } else {
        // manually fire doubleclick event only for touch screens that don't natively fire it
        if (L.Browser.touch) {
          if (oe && oe.sourceCapabilities.firesTouchEvents) {
            // To generate a 'real' DOM event that will have all of its corresponding core
            // properties (originalEvent, latlng, etc.), use Leaflet's `#map._fireDOMEvent` (Leaflet 1.5.1 source)
            map._fireDOMEvent(oe, 'dblclick', [map]);
          }
        }
      }
    }, 250);
  },
```

### 2. **Re-write Leaflet's standard L.Handler `enable` and `disable` methods**

- Straight from the Leaflet 1.5.1 source code with our (annotated) additions:
```JS
// @method enable(): this
// Enables the handler
enable: function () {
  if (this._enabled) { return this; }

  // optional - ensure any other dblclick map handlers are turned off.
  if (map.doubleClickZoom.enabled() || map.doubleClickLabels.enabled()) {
    map.doubleClickZoom.disable();
    map.doubleClickLabels.disable()
  }

  this._map.fire('singleclickon'); // required - it tells our classes to stop listening for map `click`

  this._enabled = true;
  this.addHooks();
  return this;
},

// @method disable(): this
// Disables the handler
disable: function () {
  if (!this._enabled) { return this; }

  this._map.fire('singleclickoff'); // required - our classes will start listening for map `click` again

  this._enabled = false;
  this.removeHooks();
  return this;
},
```

### 3. **Write an `_onDoubleClick` method**

- write whatever logic you'd like here, but do run the required line 1st. This is the code in our `doubleClickLabels` handler:

```JS
  _onDoubleClick: function() {
    var map = this._map;
    var labels = map._labels;

    this._resetClick(); // required - inherited from L.Map.DoubleClickZoom, it resets the `_clicked` count and clears the timeout.

    if (!labels) { return; }

    if (labels.options.opacity === 1) {
      labels.options.opacity = 0;
      labels.setOpacity(0);
    } else {
      labels.options.opacity = 1;
      labels.setOpacity(1);
    }
  },
```

### 4. **add an InitHook so that your Handler gets added on map load**

```JS
// where 'myDoubleClick` will be the way the handler is accessed on a `map` variable, and `L.Map.MyDoubleClick` is the name of the class.
L.Map.addInitHook('addHandler', 'myDoubleClick', L.Map.MyDoubleClick);
```

### 5. **_Optional_: enable the handler by default on map load**

```JS
L.Map.mergeOptions({
  myDoubleClick: true,
});
```