The texture allows you to defines samplers to use from the gpu.

## Import

```javascript
import { Texture } from "noobgl";
```

## Constructor

```javascript
new Texture(context, source);
```

* `context` the WebGL2 context of a canvas.
* `source` the source of the pixel data
  - `HTMLImageElement`
  - `HTMLCanvasElement`
  - `HTMLVideoElement`
  - `ImageBitmap`
  - `ImageData`
  - `ArrayBufferView`

## Properties

`context` the WebGL2 context of a canvas.

`source` the source of the pixel data.

`location` the location id attributed to the gpu.

`instance` the native texture instance initiated with the context.

## Methods

```javascript
.bind()
```
Makes the context pointer on the texture.

```javascript
.update()
```
Update the texture on the gpu from the source.

```javascript
.setParameter(parameter, value)
```
Set a parameter to the texture ([list of WebGL texture's parameters and values](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/texParameter)).

* `parameter` the WebGL parameter to apply.
* `value` the WebGL parameter value to apply.


```javascript
.setPixelStorageParameter(name, value)
```
Set a parameter to the pixel store ([list of WebGL pixel store's parameters and values](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/pixelStorei)).


```javascript
.getParameter(parameter)
```
Get a parameter of the texture ([list of WebGL texture's parameters](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/texParameter)).
* `parameter` the WebGL parameter to get.

```javascript
.delete()
```
Delete the texture.