---
layout: post
title:  "Augmented reality without headsets: Homemade Interactive Projection Mapping with Kinect + OpenGL"
date:   2018-06-09 19:09:17 -0400
categories: jekyll update
---

In this demo we explore a kind of AR that doesn't come with headsets or mobile screens: **interactive projection mapping**. For some examples of what interactive projection mapping is: see these [demos](https://youtu.be/EGw2JOx11IM?t=10m53s) from AWE USA 2017 or the projection mapping [blog](http://www.projection-mapping.org). Our project won't be quite as fancy: we'll just set up rudimentary hand-drawing on a projected surface:

<div style="width:100%; height: 430px">
<div class='col-3'>
<video width="202" height="400" controls loop muted>
  <source src="/assets/demo.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>
</div>
<div class='col-3'>
<img src="/assets/demo2.png" width="202" height="400">
</div>
<div class='col-3'>
</div>
</div>

To do this you will need:

1. A projector (I used this [$70 one](https://www.amazon.com/gp/product/B06ZY24M2F/ref=oh_aui_search_detailpage?ie=UTF8&psc=1))
2. A depth sensor. I use the Kinect "for Windows" V2 which gives 512x424 depth frames at 30 FPS
3. (Optional?) a decent GPU on your computer to process the images

As far as software, we'll be using OpenGL, OpenCV with CUDA, and [OpenNI](https://structure.io/openni).


## Part 1: Setup

By far the hardest part of any project like this is getting the devices to play nicely together through your computer. I will be describing the process of installation for OSX with Kinect V2, but theoretically the demo code should be able to run with any OpenNI-compatible sensor on any operating system.

### 1.0: Install CUDA (optional for speed)
CUDA accelerates many operations of OpenCV. The installation instructions found on their website (for instance their [OSX](https://docs.nvidia.com/cuda/cuda-installation-guide-mac-os-x/index.html) instructions) require specific versions of your OS and Xcode. For certain cards on OSX the installation further requires the NVIDIA Web Driver for CUDA to work correctly.

### 1.1: Install libfreenect2
[libfreenect2](https://github.com/OpenKinect/libfreenect2) is the driver software for Kinect V2. You can use [libfreenect](https://github.com/OpenKinect/libfreenect) for Kinect V1. For other sensors you're on your own.

The libfreenect2 [repo](https://github.com/OpenKinect/libfreenect2) has instructions on installing the driver, skipping the OpenNI test, which appears to only work for Kinect V1.

### 1.2: Install OpenNI2
The easiest way to install OpenNI on OSX is with Homebrew with `brew install openni2`. 

### 1.3 Install OpenCV
To install OpenCV with CUDA you will probably have to build it yourself via instructions at [https://github.com/opencv/opencv](https://github.com/opencv/opencv). For OSX 10.13 it builds with the following `cmake` flags (Kepler is the architecture of the GeForce GT 750M): 

```
cmake \
-D CMAKE_BUILD_TYPE=RELEASE \
-D CMAKE_INSTALL_PREFIX=/usr/local/opencv \
-D WITH_CUDA=ON \
-D ENABLE_FAST_MATH=1 \
-D CUDA_FAST_MATH=1 \
-D WITH_CUBLAS=1 \
-D CUDA_GENERATION=Kepler \
-D WITH_OPENNI2=ON \
..
```

To install OpenCV without CUDA it probably will suffice to use Homebrew.

### 1.4 Get the code and plug in the driver
The demo code is on GitHub at [montaguegabe/interactive-projection-mapping](https://github.com/montaguegabe/interactive-projection-mapping). It is built on the CMake setup from [opengl-tutorials](https://github.com/opengl-tutorials/ogl), which bundles GLFW, GLEW and GLM, so OpenCV and OpenNI2 are the only libraries you have to install yourself.

OpenNI2 is only a common interface. It finds the actual device drivers by looking in an `OpenNI2/Drivers` folder next to `libOpenNI2.dylib`. The repo keeps a copy of both inside `ironman/`, which is also the working directory the program runs from. For the Kinect V2, build libfreenect2 with `-DBUILD_OPENNI2_DRIVER=ON` and copy the `libfreenect2-openni2.0.dylib` it produces into `ironman/OpenNI2/Drivers`. Before going further, make sure NiViewer (from the OpenNI2 samples) can show you a depth image. If NiViewer can't see the sensor, the demo won't either.

Then generate the project:

```
git clone https://github.com/montaguegabe/interactive-projection-mapping.git
cd interactive-projection-mapping
mkdir build && cd build
cmake .. -G Xcode
open Ironman.xcodeproj
```

Select the `ironman` scheme and, under Edit Scheme → Run → Arguments, add any environment variables your driver needs. For me that is `LIBFREENECT2_PIPELINE=cuda`. This is where the GPU actually earns its keep: libfreenect2 has to turn the Kinect's raw infrared frames into depth, and it can do that on the CPU, with OpenCL or with CUDA. `OpenNI.ini` in the `ironman` folder has logging set to verbose, which helps a lot when the device doesn't show up.

## Part 2: Getting depth frames out of OpenNI
All of the sensor code lives in a small `Sensor` class. Opening the device and starting a depth stream looks like this:

```cpp
OpenNI::initialize();
m_device.open(openni::ANY_DEVICE);

const openni::SensorInfo* info = m_device.getSensorInfo(openni::SENSOR_DEPTH);
const openni::VideoMode mode = info->getSupportedVideoModes()[0];
// For the Kinect V2: 512x424 at 30 FPS, 1 mm per unit

m_depthStream.create(m_device, openni::SENSOR_DEPTH);
m_depthStream.start();
m_depthStream.setVideoMode(mode);
```

The first video mode is not guaranteed to be the same on every sensor. The code asserts that it is 512x424 at 30 FPS in `PIXEL_FORMAT_DEPTH_1_MM`, so if you use something other than a Kinect V2, change `Sensor::WIDTH` and `Sensor::HEIGHT` and pick the right mode.

Each frame is an array of `unsigned short`s, one per pixel, giving the distance from the sensor in millimeters (0 where the sensor couldn't tell). Rather than copying it, the code points an OpenCV matrix straight at OpenNI's buffer:

```cpp
cv::Mat depthMat(cv::Size(Sensor::WIDTH, Sensor::HEIGHT), CV_16UC1);

void Sensor::waitForImage(cv::Mat &outMat) {
    openni::Status rc = m_depthStream.readFrame(&m_depthFrame);
    if (rc == openni::STATUS_OK && m_depthFrame.isValid()) {
        outMat.data = (uchar*) m_depthFrame.getData();
    }
}
```

`readFrame` blocks until the next frame arrives, so the main loop ends up running at the sensor's 30 FPS. Be careful with this shortcut: the matrix is only valid until the next `readFrame`, so `clone()` it if you want to keep a frame around (we will in Part 5).

## Part 3: Putting the depth image on the wall with OpenGL
The rendering is about as simple as OpenGL gets: one quad (two triangles) that covers the whole window, textured with the depth image. Every frame the depth matrix is uploaded as a single-channel 16-bit texture:

```cpp
glTexImage2D(GL_TEXTURE_2D, 0, GL_R16, mat.cols, mat.rows, 0,
             GL_RED, GL_UNSIGNED_SHORT, mat.ptr());
```

Because the internal format is `GL_R16`, the shader sees each value scaled into 0 to 1, so 1 unit in the shader is 65,535 mm and 1 mm is about 0.000015. Keep that in mind when reading the thresholds below.

For a first test, the fragment shader turns depth into a repeating rainbow so that you can see contour bands move across your hand:

```glsl
float scalar = texture(depthTextureSampler, UV).r;
color = scalar < 0.01f ? vec3(0.0f) : colormap(fract(scalar * 250.0f));
```

`fract(scalar * 250.0)` wraps every 1/250 of the range, so a band repeats about every 26 cm. The `colormap` function is a piecewise-linear rainbow; the full shader is in the repo.

Run it, drag the window onto the projector's display and make it full screen. You should see the depth image projected onto the wall, but it won't line up with anything. The Kinect and the projector sit in different places, point in slightly different directions and have different fields of view. Fixing that is the next part.

## Part 4: Lining up the sensor and the projector
We need a function that takes a point in the depth image and says where on the projector's image that same point on the wall is. For a flat surface that function is a **homography**: a 3x3 matrix that maps one view of a plane to another, perspective distortion included. A homography is fixed by four pairs of matching points, and OpenCV will solve for it with `cv::getPerspectiveTransform`.

To collect the four pairs:

1. Press `1`. The depth image is drawn filling the whole window, untransformed.
2. Hold something (your finger works) on the wall at the top-left corner of the projected image.
3. Click on that object where it appears in the projected depth image.
4. Repeat with `2`, `3` and `4` for the top-right, bottom-left and bottom-right corners.

Each click is stored in normalized device coordinates (-1 to 1), and once all four are set the code solves for the matrix that sends those clicks to the corners of the screen:

```cpp
const std::vector<cv::Point2f> screenCorners = {
    {-1.0f,  1.0f}, { 1.0f,  1.0f},   // top left, top right
    {-1.0f, -1.0f}, { 1.0f, -1.0f}    // bottom left, bottom right
};
cv::Mat H = cv::getPerspectiveTransform(g_calibPoints, screenCorners);
```

Now we want the GPU to apply `H` to the quad. The vertex shader already multiplies each vertex by a 4x4 `MVP` matrix, and the GPU divides by `w` afterwards. That divide is exactly the division a homography needs, so we can put the 3x3 matrix into the x, y and w rows and columns of a 4x4 matrix and leave z alone:

```
| h00 h01  0  h02 |
| h10 h11  0  h12 |
|  0   0   1   0  |
| h20 h21  0  h22 |
```

That is what `proj3dTo4d` in `util.h` does. It is followed by a transpose, since OpenCV stores matrices row by row and GLM column by column. The result goes in as the `MVP` uniform, and the depth image now lands on the wall where the things it is measuring actually are. The matrix is saved to `homography.matrix` on exit and loaded on startup, so you only calibrate again when you move the projector or the sensor.

## Part 5: Drawing with your hands
Lined-up depth is not very interesting on its own: the wall is just one flat color. What we care about is what is *in front of* the wall. So the program saves one frame of the empty scene as a background (the first frame it receives, or whenever you press `B`) and passes both images to the shader. The shader subtracts them:

```glsl
float depth   = texture(depthTextureSampler, UV).r;
float depthBG = texture(depthBGTextureSampler, UV).r;
float scalar  = depthBG - depth;      // how far in front of the wall

float maxColor = 0.007;               // about 46 cm
if (scalar < 0.0005) {                // about 3 cm: sensor noise, ignore
    color = vec4(0.0);
} else if (scalar > maxColor) {       // too far from the wall: ignore
    color = vec4(1.0, 1.0, 1.0, 0.0);
} else {
    vec4 map = colormap(scalar / maxColor);
    color = vec4(map.rgb, scalar / maxColor);
}
```

Anything within about 3 cm of the wall is treated as noise. The Kinect's depth jitters by a few millimeters, and more at the edges of objects. Anything more than about 46 cm out, like the rest of your arm or your body, is fully transparent. In between, the color and the opacity both depend on how far from the wall your hand is.

The drawing comes from one more trick: the program never clears the screen. With alpha blending on (`glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)`) and the `glClear` call removed, every frame is painted over the previous ones. Pixels with nothing in front of them have an alpha of 0 and leave what was there before. Wherever your hand passes, it leaves color behind, and that's the drawing in the video at the top. To start over, restart the program.

The full set of controls:

| Key | Action |
|---|---|
| `1`-`4` | Set a calibration corner (then click it) |
| `B` | Save the current frame as the background |
| `Space` | Pause the depth stream |
| Drag in a corner of the window | Nudge that corner of the quad (hold Shift to move the whole quad) |
| `=` / `-` | Grow or shrink the quad (hold Shift for fine steps) |
| `S` | Save the quad corners to `quad.corners` |
| `Esc` | Quit (saves the homography) |

The corner controls came before the homography: they let you line the image up by hand. With a good calibration you can leave them alone.

## Where this falls short
This is a long way from the AWE demos, and the limits show quickly:

* **It only works on a flat surface.** One homography describes one plane. To project accurately onto objects you would need to calibrate the sensor and the projector in 3D and render the actual geometry.
* **You draw by hovering, not touching.** The 3 cm noise floor means the program can't tell your fingertip touching the wall from one held just above it. Real touch input needs a tighter threshold, some smoothing over time and a way to pick out fingertips from the rest of the hand.
* **The projector also lights up your hand**, as you can see in the photo above, and your hand casts a shadow on the spot you are drawing on.

Those are the next things to try: finding fingertips in the background-subtracted image (this is where OpenCV with CUDA earns its place), adding an eraser and a color picker, and eventually making the wall into a touch screen. That last one is why the code still goes by its working name, Ironman.
