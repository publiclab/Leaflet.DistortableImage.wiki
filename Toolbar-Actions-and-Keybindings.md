## Single Image Interface

Defaults:

* **L.BorderAction** (<kbd>b</kbd>)
  * Toggles a thin border around the overlay.
* **L.DeleteAction** (<kbd>backscpace</kbd>, <kbd>delete</kbd>)
  * Permanently deletes the image from the map. Uses a `confirm()` modal dialog.
  * windows `backspace` / mac `delete`
* **L.DistortAction** (<kbd>d</kbd>)
  * Sets `distort` mode.
* **L.DragAction**
  * Sets `drag` mode.
* **L.ExportAction** (<kbd>e</kbd>)
* **L.FreeRotateAction** (<kbd>f</kbd>)
  * Sets `freeRotate` mode.
* **L.LockAction** (<kbd>l</kbd>, <kbd>u</kbd>)
  * Toggles between `lock` mode and the initially set default mode (`distort` by default).
* **L.OpacityAction** (<kbd>o</kbd>)
* **L.RotateAction** (<kbd>r</kbd>):
  * Sets `rotate` mode.
* **L.ScaleAction** (<kbd>s</kbd>):
  * Sets `scale` mode.

 Addons:
* **L.RestoreAction**
  * Restores the image to its natural dimensions, scale, rotation, and location on the map.
* **L.StackAction** (<kbd>q</kbd>, <kbd>a</kbd>)
  * Switch an image's overlap compared to neighboring images back and forth into view. Employs [`bringToFront()`](https://leafletjs.com/reference-1.5.0.html\#imageoverlay-bringtofront) and [`bringToBack()`](https://leafletjs.com/reference-1.5.0.html#imageoverlay-bringtoback) from the Leaflet API.
* **L.GeolocateAction (WIP)**

## Multiple Image Interface

Defaults:

* **L.ExportAction** (<kbd>e</kbd>)
* **L.DeleteAction** (<kbd>backscpace</kbd>, <kbd>delete</kbd>)
  * Permanently deletes a collection of images from the map.
* **L.LockAction** (<kbd>l</kbd>)
  * Sets `lock` mode for a collection of images.
* **L.UnlockAction** (<kbd>u</kbd>)
  * Unsets `lock` mode for a collection of images.