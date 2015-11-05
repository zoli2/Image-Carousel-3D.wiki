Welcome to the ImageCarousel wiki!

# Image Carousel
## Annotations for *carousel.js* - See project files

##### To have a responsive webpage, every dimension is relative to the width (w) of the page section that contains the image carousel.

##### Seen from an angle, the pictures move on a ellipsis. Seen from top, the pictures move on a circle.
> The long diameter / major axis of the ellipsis is 0.6 * w long. Consider the minor axis half as long as the major axis.

##### A picture is closest to the viewer, when its position coordinates are:
> (w/2, 0.77 * w * 0.55)

> where w * 0.55 is the height of the page section
> that contains the image carousel.
	
##### There are 720 animation frames required for a full rotation. The carousel makes a rotation step of 360/720 = 0.5 degrees with each animation frame.

##### The rotation step count is kept in a global variable, to be updated by two functions: *function rotateImages( )* and *function rotateToNext(clockwise)* as the user clicks or taps the buttons "Start/Stop", "Step Clockwise", and "Step Back".

![Alt FIG.1 Image Carousel picture coordinates and rotation angle](http://codebricks.com/carousel/images/imgCarousel.jpeg)

##### *function placeImages( )* iterates through the pictures to update their rotation angle *alpha* (basically initial value + 0.5 degrees \* step count) and their width, and to call *moveImage(imageID, alpha)* for each picture.

##### On display the image width and height get smaller as the distance to display grows. The distance to display changes with the rotation angle *alpha*, and so does the image width too.
	imageToMove.width = 0.09 * w * (2 + Math.sin(alpha)/2); 
	// The image width ranges between 1.5 * 0.09 * w and 2.5 * 0.09 * w .
> When w = 1000px, max image width is 90 * 2.5 = 225px, and 
> min image width is 90 * 1.5 = 135px. 
> The image height is updated automatically by the browser.

##### *function moveImage(imageId, alpha)* updates the position of an image. *alpha* is the rotation angle.
	var x = w/2 - theImage.width/2;
	var y = 0.77 * w * 0.55 - theImage.height/2;
	theImage.style.left = (x + 0.6 * w/2 * Math.cos(alpha)) + "px"; 
	theImage.style.top = ((y + 0.6 * w/2 * Math.sin(alpha))/2) + "px";
	// The minor axis is considered half as long as the major axis.
	
##### The pictures are always parallel to the display.


