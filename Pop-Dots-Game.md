Let's dive right in, shall we?

First let's start with a simple Rectangle:

[Block](http://www.khanacademy.org/cs/block/1386802506)

Make it move when you move the Mouse around:

[Move Block with Mouse](http://www.khanacademy.org/cs/move-block-with-mouse/1386917074)

Now we'll get rid of the smeary trails by refreshing the Background before each redraw.

[Erase the Screen](http://www.khanacademy.org/cs/erase-the-screen/1386806790)

We'll change our Paddle Width and constrain it's Y Position to the lower part of the Screen:

[Get the Paddle](http://www.khanacademy.org/cs/get-the-paddle/1386015688)

Observe how the Paddle is Positioned so it's Left side follows the Mouse. Let's make it so the Mouse Position is adjusted to the Paddle's Center:

[Center Paddle to Mouse](http://www.khanacademy.org/cs/center-paddle-to-mouse/1386910503)

If we're going to have things bouncing off the top of our Paddle later on, we're going to want to know where the Left, Top and Right sides of our Paddle are.  Just to plan ahead a bit, we will go ahead and convert the absolute (numerical) values in our Rectangle into named Variables. This will make the code more readable as well as make it easier to "tune" our program later on. For instance, if we want to change our Paddle Height or Y Position later, we don't have to search through the code to find it. All of our Game's Parameters are easily accessible at the top of our code :)

[Operators & Constants](http://www.khanacademy.org/cs/operators-and-constants/1386979570)

OK, now that we've got our Paddle out of the way, let's put that aside for a moment and work on some Ball logistics, starting from Dot:

[Have a Ball](http://www.khanacademy.org/cs/have-a-ball/1387185069)

and of course same old schtick, let's attach some Variables to our Ball:

[Variaball](http://www.khanacademy.org/cs/variaball/1387168301)

Let's add some Motion to our Ball:

[Get a Move On](http://www.khanacademy.org/cs/get-a-move-on/1387137747)

Instead of updating the Motion using the Absolute value (1), we assign a Variable at the top for tweakability:

[Speed Ball](http://www.khanacademy.org/cs/speed-ball/1387148655)

OK Great! Now our Ball goes right off the Screen. Let's make it Reverse Direction when it reaches the edge of the screen:

[Add a Little Bounce](http://www.khanacademy.org/cs/add-a-little-bounce/1387269292)