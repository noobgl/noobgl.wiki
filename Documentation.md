# WebGL2

This object is only a shortcut to [`window.WebGL2RenderingContext`](https://developer.mozilla.org/docs/Web/API/WebGL2RenderingContext).

```javascript
import { WebGL2 } from "noobgl";
```

# Program

The program is the core of the rendering process, it must be feeded with shaders, attributes and uniforms to finaly perform a rendering onto the canvas.

## Import

```javascript
import { Program } from "noobgl";
```

## Constructor

```javascript
new Program(context);
```

* `context` the WebGL2 context of a canvas.

## Properties

`.context` the context the program use to process and render.

`.instance` the native program instance initiated with the context.

`.shader` the shader currently attached to the program (_default `null`_).

`.drawLength` the amount of indices of the vertex array attribute.

`.drawSize` the size of each element in the vertex array attribute.

## Methods

```javascript
.enable(...WebGL2Constants)
```
Enable specific WebGL capabilities for this context.
* `...WebGL2Constants` a list of WebGL capabilities (more info [here](https://developer.mozilla.org/fr/docs/Web/API/WebGLRenderingContext/activer))
  - `BLEND`
  - `CULL_FACE`
  - `DEPTH_TEST`
  - `DITHER`
  - `POLYGON_OFFSET_FILL`
  - `SAMPLE_ALPHA_TO_COVERAGE`
  - `SAMPLE_COVERAGE`
  - `SCISSOR_TEST`
  - `STENCIL_TEST`
  - `RASTERIZER_DISCARD`

***

```javascript
.attachShader(shader)
```
Attach vertex & fragment shaders to the program.
* `shader` an instance of `Shader`

***

```javascript
.detachShader()
```
Detach the current vertex & fragment shaders from the program.

***

```javascript
.setAttribute(name, data, size, type)
```
Enable, define and feed the shader's attribute with data.
* `name` the name of the attribute in the shader.
* `data` the array of data to provide to the attribute.
  - `ArrayBuffer`
  - `SharedArrayBuffer`
  - `ArrayBufferView`
* `size` the size of the buffer object's data store.
* `type` a WebGL constant specifying the binding point
  - `ARRAY_BUFFER`
  - `ELEMENT_ARRAY_BUFFER`
  - `COPY_READ_BUFFER`
  - `COPY_WRITE_BUFFER`
  - `TRANSFORM_FEEDBACK_BUFFER`
  - `UNIFORM_BUFFER`
  - `PIXEL_PACK_BUFFER`
  - `PIXEL_UNPACK_BUFFER`

***

```javascript
.setVertexAttribute(name, data, size)
```
Enable, define and feed the shader's vertex attribute with data.
* `name` the name of attribute in the shader.
* `data` the array of data to provide to the attribute.
  - `ArrayBuffer`
  - `SharedArrayBuffer`
  - `ArrayBufferView`
* `size` the size of the buffer object's data store.

***

```javascript
.setUniform(name, type, ...values)
```
Feed the shader's uniform with data.
* `name` the name of the uniform in the shader.
* `type` the type of data that the uniform stores, it can be `i` for integers or `f` for floats.
* `...values` a list of values (from 1 to 4).

***

```javascript
.setUniformMatrix(name, matrix, transpose)
```
Feed the shader's matrix uniform with data.
* `name` the name of the uniform in the shader.
* `matrix` a `Float32Array` representing the matrix2, matrix3 or matrix4.
* `transpose` a `Boolean` defining whether or not the matrix must be transposed (default `false`).

***

```javascript
.link()
```
Link the program to the WebGL context and validate the link status. If an error occurs, it delete the program.

***

```javascript
.use()
```
Set this program to be used by the WebGL context.

***

```javascript
.render(mode, offset, length)
```
Renders the current program and its shaders onto the canvas.
* `mode` the drawing mode to use to render the program (default `TRIANGLES`).
  - `POINTS`
  - `LINE_STRIP`
  - `LINE_LOOP`
  - `LINES`
  - `TRIANGLE_STRIP`
  - `TRIANGLE_FAN`
  - `TRIANGLES`
* `offset` the starting index in the vertex array (default 0).
* `length` the number of indices to render from the vertex array (default, all the vertex array).

***

```javascript
.delete()
```
Delete the program.

# Shader

The shader is the main things that defines where vertices are going to be drawn and how they look like.

## Import

```javascript
import { Shader } from "noobgl";
```

## Constructor

```javascript
new Shader(context, vertexSource, fragmentSource);
```

* `context` the WebGL2 context of a canvas.
* `vertexSource` a string containing the vertex shader program.
* `fragmentSource` a string containing the fragment shader program.

## Properties

`.context` the context the shader use to transfer and compile.

`.vertex` the native vertex shader instance initiated with the context.

`.fragment` the native fragment shader instance initiated with the context.

## Methods

```javascript
.delete()
```
Delete the vertex and the fragment shader.

# Texture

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

# Compressed Texture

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