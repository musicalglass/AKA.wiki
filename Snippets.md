```
<Description> descriptionHere . </Description> 
```
### Fonts
```
//Define custom Font. These are the current choices:
// sans-serif, serif, monospace, fantasy, cursive
// example: createFont("fantasy", 18); //
// createFont ("monospace Bold", 12);
// createFont ("cursive Italic", 12);

textFont(createFont("sans-serif", 18),14); 
fill(0);
textSize(30);
textAlign(CENTER,BOTTOM);
text("Snippets", 200, 100);
textAlign(0,0);
```
### Key Pressed / Mouse Pressed
```
keyPressed = function(){ text("Key Pressed",35,60); };
keyReleased = function(){ text("Key Released",35,114); };
keyTyped = function(){ text("keyTyped" ,35,86); };
mousePressed = function(){ text("mousePressed",35,210); };
mouseClicked = function(){ text("Mouse Clicked ",35,250); };
```

### For Loop Count Up
```
for (var i = 0; i < 8; i += 1) {  } 
```

### For Loop Count Down
```
for (var i = 8; i > 0; i -= 1) {  } 
```

### Function
```
var functionName = function(){  
}; 
```

### Sin + Cos Orbital Path
```
angleMode = "radians"; 
var angle = 0.0; 
var sinY, cosX;
var radius = 190; // how big the orbit is
for(var i = 0; i < 32; i++){ // For Loop, Draw Loop, whatever
    // calculate coordinates of the orbit using sin and cos
    sinY = (sin(angle) * radius);
    cosX = (cos(angle) * radius);
// Update angle. This is what animates everything.
   angle -= 0.1;
} 
```

### State Machine using Switch / Case
```
var gameState = "Intro";
switch( gameState ) {
  case "Intro": 
    break; 

 case 1: 
    break;

    default:
    break;
}
```

### Getting The Current Time
```
var h = hour();
var m = minute();
var s = second();
var ms = m.toString();
var ss = s.toString();
if(ms.length < 2) {
    ms = "0"+ms;
}
if(ss.length < 2) {
    ss = "0"+ss;
}
var tm = h+":"+ms+":"+ss;
fill(0);
text("Time is "+tm, 10, 10);
```

### Nested For Loops
```
for (var x = 0; x < 4; x++){ // Rows
    for (var y = 0; y < 4; y++){ // Columns
        // Do it 32 times ;)
        whatever(x,y);
    } 
}
```
### Using Keys For Movement
```
var x = 200;
var y = 200;
var keys=[]; // define a keys array
var keyPressed=function() {
    keys[keyCode]=true; // add the currently pressed key to the array
};
var keyReleased=function(){
    keys[keyCode]=false; // remove the released key from the array
};
draw = function() {
    background(255);
    ellipse(x,y,50,50); // draw an ellipse at x and y coordinates
    if(keys[LEFT]) { // if the LEFT arrow key is in the keys array...
        x--; // decrement x
    }
    if(keys[RIGHT]) {
        x++;
    }
    if(keys[UP]) {
        y--;
    }
    if(keys[DOWN]) {
        y++;
    }
};
```
### Ending A Program
```
// programName by yourNameHere © 2013
```