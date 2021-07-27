# Documentation

## speed(path, method, delay)

path: either url or local file path to image you wish to upload

method: either percentage or 1/100.

* Percentage is to increase/decrease speed by a percentage of the current speed

* 1/100 is to add x hundredth of a second between frames

delay: will either translate to a percentage speed increase for percentage, or hundredth of a second for 1/100

## reverse(path, params)

path: either url or local file path to image you wish to upload

params: an object used to set the following properties

* reverse: boolean - to reverse the animation

* loop: boolean - to loop the animation

* loop-count: integer - how many times to loop the image (0 for infinite)

* backAndForth: boolean - to set the animation to run to the end and then go back to the start

* noRepeat: boolean - don't repeat the first and last frame

* seconds: boolean - adds a seconds counter

* flip: boolean - flip gif vertically

* flop: boolean - flip gif horizontally

* scsize: integer - text size.  To be used with seconds

* scfont: string - text font.  To be used with seconds

* scstart: integer - number to start with, either 0 or 1.  To be used with seconds

* sctxt: integer - text after number, either 0, 1, or 2 for blank, s, or seconds.  To be used with seconds

* scborder: integer - border, either 1, 2, 3, or 4, for light, medium, strong, or very strong.  To be used with seconds

* sccolor: string - text color, either White, Black, Yellow, Red, OrangeRed, Orange, Green, Blue, VioletRed1, DeepPink, orchid, LimeGreen, gold, LightGray, silver, or DarkGray.  To be used with seconds

## rotate(path, params)

path: either url or local file path to image you wish to upload

params: an object used to set the following properties

* flip: boolean - flip gif vertically

* flop: boolean - flip gif horizontally

* rotateType: string - needs to be either rotate_90, rotate_270, rotate_180, or rotate_free

* degrees: integer - determine how many degrees to rotate the image.  Only used in conjunction with rotate_free