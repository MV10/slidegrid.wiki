## SlideGrid Help

SlideGrid is a simple Windows slideshow program that lets you divide your monitors into separate areas. It's intended for large-display or "video wall" type of presentations for events or parties. For example, a wedding DJ might set up a "ring" of 8 border displays, with a central area running the [Monkey-Hi-Hat](https://github.com/MV10/monkey-hi-hat) music visualizer. The border displays could cycle through images of the couple, friends and family, and so on, while periodically jumping into a shorter list of "highlight" images of the wedding ceremony taken earlier that same day. Or, a storefront could cycle through product images and advertising on several monitors, and the "highlight" list could periodically display the store name, information about special deals, hours of operation and contact information, QR codes, and more.

The application is 100% stand-alone and is relatively self-explanatory. A few minor features (like the button to link to this help content) haven't been implemented yet, but those are coming soon. All of the major functionality is present and tested.

The program currently supports JPG / JPEG, PNG, GIF, and BMP files because Windows has built-in support for these formats.

## Basic Concepts

"Grids" are rectangular regions on your screen(s) defined by a top left (X,Y) coordinate, the width, and the height. In Windows, the top left of the primary display is (0,0). Other displays are relative offsets from this location. For example, if you have two 1920 x 1080 displays which are side-by-side and the primary is on the left, the top corner of the secondary display on the right is (1920, 0) -- it is offset by the width of the primary display on the left.

The "Content" list contains directories and image files which are shown in various sequences in the different grid regions. The "Highlights" list is similar but this is typically a shorter list and these images are meant to be periodically shown at random intervals. These could be advertising, announcements, or anything else. A slideshow must contain Content files, but Highlight files are optional.

Additional help pages will be added in the near future.