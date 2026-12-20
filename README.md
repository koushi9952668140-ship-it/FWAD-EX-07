EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Drawing Application</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>My Drawing Studio</h1>
        <p>Create your imagination on canvas!</p>
    </header>

    <div class="container">

        <div class="toolbar">

            <h3>Drawing Tools</h3>

            <label>Select Shape</label>
            <select id="shape">
                <option value="line">Line</option>
                <option value="rectangle">Rectangle</option>
                <option value="circle">Circle</option>
            </select>

            <label>Drawing Color</label>
            <input type="color" id="color" value="#0000ff">

            <label>Line Width</label>
            <input type="range" id="width"
                   min="1" max="20" value="3">

            <button id="erase">Eraser</button>
            <button id="clear">Clear Canvas</button>

        </div>

        <div class="drawing-area">
            <h2>Drawing Canvas</h2>
            <canvas id="canvas" width="700" height="400"></canvas>
        </div>

    </div>

    <footer>
        <p>Created by: Koushika</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>
~~~
OUTPUT
<img width="1904" height="931" alt="{9F1676FC-575D-40F7-9690-6D71C19DFD77}" src="https://github.com/user-attachments/assets/9a9da670-6edb-4a80-8873-19a3e068253f" />


RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
