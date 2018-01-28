The compressed texture allows you to defines gpu-optimized samplers to use from the gpu.

## Import

```javascript
import { CompressedTexture } from "noobgl";
```

## Constructor

```javascript
new CompressedTexture(context, data);
```

* `context` the WebGL2 context of a canvas.
* `source` an array buffer of a `WEBGL_compressed_texture_s3tc` compressed texture ([more informations](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/compressedTexImage2D)).
  - `DXT1`
  - `DXT5`

## Extends

The `CompressedTexture` class extends the `Texture` and inherits from all its properties and methods.

## Methods

```javascript
.update()
```
Update the texture on the gpu from the source.