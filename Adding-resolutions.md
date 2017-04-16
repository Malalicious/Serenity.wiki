By default I have added 1920x1080 and 1280x720 for each module. Additional resolutions can be added to each module by creating a new `Fov` object and adding it to the list of fovs per module. For example the following are currently defined inside the `Modules/Aimbot.cs` file:

`            Fovs = new List<Fov>
            {
                new Fov { Resolution = new Point(1920, 1080), FieldOfView = new Rectangle(775, 410, 370, 185), RangeValues = new Point(45, 56), Tolerance = new Point(2, 2) },
                new Fov { Resolution = new Point(1280, 720), FieldOfView = new Rectangle(500, 300, 245, 120), RangeValues = new Point(30, 42), Tolerance = new Point(2, 2) }
            };`

Adding an aditional resolution requires a few properties to be defined.

## Resolution
The resolution is a point containing the width and height of the resolution. For example: 
`Resolution = new Point(1440, 900)`

## Field of view
The field of view is the area on the screen the module will process to find the specific color. This property accepts a rectangle. A rectangle requires: the amount of pixels from the left edge of the screen, the amount of pixels from the top of the screen, the width of the box and the height of the box.
`FieldOfView = new Rectangle(500, 100, 1000, 800)`

Keep in mind that your kill messages have the same red color as the healthbar. Making the box bigger may cause the search algorithm to find wrong positions. Current field of views are optimal for the resolutions.

Finding Fovs can be done multiple ways. The easiest way is by simply taking a screenshot ingame and use something like paint to find the rectangle. A rectangle takes the values: X, Y, Width, Height. Below is a screenshot to demonstrate how the 1280 x 720 Fov was determined.

![](http://i67.tinypic.com/34imh47.png)
[Click to view the image](http://i67.tinypic.com/34imh47.png)

Inside the arrows are the values of the rectangle. Just compare them to the FieldOfView value of 1280x720 of the Aimbot and hopefully you'll see the pattern.

## Range values
The range values define the correction made. When the search algorithm finds the color required, the mouse will be moved to the found location + the correction set in the range values. This is used to move from the outer-left corner of the healthbar towards the body of the hero itself.
`RangeValues = new Point(20, 20)`

## Tolerance
In order to fix some of the shaking, I added some tolerance. When the search algorithm finds a location to move the mouse to, the mouse will move towards this position and won't stop until this position is reached. Due to targets moving it is possible that this position will never be reached exactly. Adding tolerance makes the mouse movement stop when a position is reached within the given tolerance. By default the aimbot allows two pixels tolerance to each side. Increasing this number will reduce accuracy but decreases shaking.
`Tolerance = new Point(5, 5)`