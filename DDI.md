The **Display Device Interface** (**DDI**) is the low-level graphics API for Glidix. It consists of a kernel graphics driver (the _kernel driver_) which exposes its functionality via a special file under `/dev` (typically through `ioctl()` calls). The `ioctl()` calls are driver-specific, and so the `libddi` library abstracts away differences between kernel drivers, by using a matching _DDI driver_, which works in userspace and translates higher-level DDI calls into kernel driver `ioctl()`s. The whole API is available via the `<libddi.h>` header, and linking with `-lddi`.

## Surface

A DDI surface is a 2D grid of pixels, so basically an image. It has a specific format (described by the `DDIPixelFormat` structure), width, and height. It is represented by the opaque structure `DDISurface`. It can be created using `ddiCreateSurface()` or loaded from a PNG using `ddiLoadPNG()`. It can be converted to a different pixel format using `ddiConvertSurface()`, and a PNG can be loaded and immediately converted using `ddiLoadAndConvertPNG()`. It uses `libpng` (a third-party library) internally to handle PNG loading.

Part of a surface can be replaced with part of another by calling `ddiOverlay()`, or it can be alpha-blended onto another surface using `ddiBlit()`.

Whenever possible, all DDI calls are hardware-accelerated, and so the actual pixel data might be in GPU memory.

## Shared Surfaces

A surface can be _shared_ with other applications. This is done by creating a surface as shared (using the `DDI_SHARED` flag), and obtaining an ID via the `id` field of a `DDISurface`. This ID can be passed to another application and, if it has permission, it can call `ddiOpenSurface()` to get a handle to this surface. This is primarily used by [[GWM]] - an application creates a surface to display on a window, shares it with the window manager, and sends a command to display it in a window.

## Render Targets

If a surface is created with the `DDI_RENDER_TARGET` flag, then it is available for creation of a rendering context such as an OpenGL context.

## Text Rendering

The `libddi` library uses the concept of a _pen_ (`DDIPen`) to draw text and graphically manipulate it (such as translating mouse positions into text positions).