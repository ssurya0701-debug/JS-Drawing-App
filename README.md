# Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
## Date:
## AIM

To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

## ALGORITHM

1. Create an HTML page.
2. Add a `<canvas>` element to create the drawing area.
3. Add a drop-down list to select the shape (Line, Rectangle, or Circle).
4. Obtain the canvas context using `getContext("2d")`.
5. Capture the starting coordinates when the mouse button is pressed (`mousedown`).
6. Capture the ending coordinates when the mouse button is released (`mouseup`).
7. Determine the selected shape from the drop-down list.
8. Draw the selected shape:
   - Use `moveTo()` and `lineTo()` for a line.
   - Use `strokeRect()` for a rectangle.
   - Use `arc()` for a circle.
9. Display the drawn shape on the canvas.

## PROGRAM

<h1>🎨 Creative Drawing App</h1>
<p class="subtitle">Express your creativity with digital drawing!</p>

<div class="toolbar">

    <div class="tool">
        <label>Select Shape</label>
        <select id="shape">
            <option value="line">Line</option>
            <option value="circle">Circle</option>
            <option value="rectangle">Rectangle</option>
        </select>
    </div>

    <div class="tool">
        <label>Drawing Color</label>
        <input type="color" id="color" value="#000000">
    </div>

    <div class="tool">
        <label>Line Width</label>
        <input type="range" id="width" min="1" max="30" value="5">
        <span id="widthValue">5 px</span>
    </div>

    <button id="erase">🧽 Erase</button>
    <button id="clear">🗑 Clear Canvas</button>

</div>

<div class="canvas-container">
    <canvas id="canvas"></canvas>
</div>

<p class="footer">
    Designed using HTML, CSS and JavaScript
</p>





## OUTPUT
<img width="1568" height="932" alt="Screenshot 2026-11-29 211749" src="https://github.com/user-attachments/assets/f452d5e1-9c54-4294-979c-10006bd303da" />




## RESULT

A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.

