This should tell you everything you need to know to complete the Make It Rain Project at Khan Academy.
First let's draw a single drop:

<code>noStroke();<br><br>
fill(0, 200, 255);<br><br>
ellipse(200, 100, 10, 10);</code>

Now we'll make our raindrop fall. 
First we'll want to put everything in a draw function:

``draw = function() {

noStroke();

fill(0, 200, 255);

ellipse(200, 100, 10, 10);

};``

We want it to move down in the Y axis, so we'll replace the Y value with a Variable:

``var dropY = 100;



draw = function() {

noStroke();

fill(0, 200, 255);

ellipse(200, dropY, 10, 10);

};``

Now to animate it, we will update the Variable inside the draw function:

``var dropY = 100;



draw = function() {

noStroke();

fill(0, 200, 255);

dropY = dropY + 1;

ellipse(200, dropY, 10, 10);

};``

This of course leaves a trail behind it, so we'll add a background color:

``var dropY = 100;

draw = function() {
background(204, 247, 255);
noStroke();
fill(0, 200, 255);
dropY = dropY + 1;
ellipse(200, dropY, 10, 10);
};``

Hit the Restart button to see your drop slowly falling.
So we maybe want to adjust the speed of our drop, but we don'y know by how much yet. We'll replace the 1 with a Variable for speed and put it at the top of our program:

``var speed = 4;
var dropY = 100;

draw = function() {
background(204, 247, 255);
noStroke();
fill(0, 200, 255);
dropY += speed;
ellipse(200, dropY, 10, 10);
};``