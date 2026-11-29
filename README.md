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

'''<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Creative Drawing App</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #667eea, #764ba2);
    min-height: 100vh;
    padding: 25px;
}

.container {
    max-width: 1100px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 18px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

h1 {
    text-align: center;
    color: #5145a5;
    margin-bottom: 10px;
}

.subtitle {
    text-align: center;
    color: #666;
    margin-bottom: 25px;
}

.toolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
    align-items: center;
    justify-content: center;
    background: #f1f2ff;
    padding: 18px;
    border-radius: 12px;
    margin-bottom: 20px;
}

.tool {
    display: flex;
    flex-direction: column;
    gap: 7px;
}

label {
    font-weight: bold;
    color: #444;
    font-size: 14px;
}

select, input, button {
    padding: 10px;
    border-radius: 7px;
    border: 1px solid #ccc;
    cursor: pointer;
}

input[type="color"] {
    width: 55px;
    height: 40px;
    padding: 3px;
}

input[type="range"] {
    width: 110px;
}

button {
    border: none;
    background: #6255d9;
    color: white;
    font-weight: bold;
    transition: 0.3s;
}

button:hover {
    background: #4234b5;
    transform: translateY(-2px);
}

button.active {
    background: #e74c3c;
}

.canvas-container {
    width: 100%;
    border: 3px solid #6255d9;
    border-radius: 12px;
    overflow: hidden;
    background: white;
}

canvas {
    display: block;
    width: 100%;
    height: 450px;
    cursor: crosshair;
    touch-action: none;
}

.footer {
    text-align: center;
    margin-top: 20px;
    color: #777;
    font-size: 13px;
}

@media(max-width:600px) {
    body {
        padding: 10px;
    }

    .container {
        padding: 15px;
    }

    canvas {
        height: 350px;
    }
}
</style>
</head>

<body>

<div class="container">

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
            <input type="range" id="width"
                   min="1" max="30" value="5">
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

</div>

<script>

const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

const shape = document.getElementById("shape");
const color = document.getElementById("color");
const width = document.getElementById("width");
const widthValue = document.getElementById("widthValue");

const clearBtn = document.getElementById("clear");
const eraseBtn = document.getElementById("erase");

let drawing = false;
let startX, startY;
let snapshot;
let erasing = false;

function resizeCanvas() {
    const oldCanvas = document.createElement("canvas");
    oldCanvas.width = canvas.width;
    oldCanvas.height = canvas.height;
    oldCanvas.getContext("2d").drawImage(canvas, 0, 0);

    const rect = canvas.getBoundingClientRect();
    const dpr = window.devicePixelRatio || 1;

    canvas.width = rect.width * dpr;
    canvas.height = rect.height * dpr;

    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.drawImage(
        oldCanvas, 0, 0,
        oldCanvas.width, oldCanvas.height,
        0, 0, rect.width, rect.height
    );
}

resizeCanvas();

function getPosition(e) {
    const rect = canvas.getBoundingClientRect();

    return {
        x: e.clientX - rect.left,
        y: e.clientY - rect.top
    };
}

width.addEventListener("input", () => {
    widthValue.textContent = width.value + " px";
});

canvas.addEventListener("pointerdown", (e) => {
    drawing = true;

    const pos = getPosition(e);

    startX = pos.x;
    startY = pos.y;

    snapshot = ctx.getImageData(
        0, 0, canvas.width, canvas.height
    );

    canvas.setPointerCapture(e.pointerId);
});

canvas.addEventListener("pointermove", (e) => {
    if (!drawing) return;

    const pos = getPosition(e);

    ctx.putImageData(snapshot, 0, 0);

    ctx.beginPath();

    ctx.lineWidth = width.value;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";

    ctx.strokeStyle = erasing ? "#ffffff" : color.value;

    const selectedShape = shape.value;

    if (selectedShape === "line") {

        ctx.moveTo(startX, startY);
        ctx.lineTo(pos.x, pos.y);

    }

    else if (selectedShape === "rectangle") {

        ctx.rect(
            startX,
            startY,
            pos.x - startX,
            pos.y - startY
        );

    }

    else if (selectedShape === "circle") {

        const radius = Math.sqrt(
            Math.pow(pos.x - startX, 2) +
            Math.pow(pos.y - startY, 2)
        );

        ctx.arc(startX, startY, radius, 0, Math.PI * 2);

    }

    ctx.stroke();
});

function stopDrawing() {
    drawing = false;
}

canvas.addEventListener("pointerup", stopDrawing);
canvas.addEventListener("pointercancel", stopDrawing);

eraseBtn.addEventListener("click", () => {
    erasing = !erasing;

    eraseBtn.classList.toggle("active", erasing);

    eraseBtn.textContent = erasing
        ? "✏️ Stop Erasing"
        : "🧽 Erase";
});

clearBtn.addEventListener("click", () => {

    ctx.clearRect(
        0, 0, canvas.width, canvas.height
    );

    erasing = false;
    eraseBtn.classList.remove("active");
    eraseBtn.textContent = "🧽 Erase";

});

window.addEventListener("resize", resizeCanvas);

</script>

</body>
</html>'''




## OUTPUT
<img width="1568" height="932" alt="Screenshot 2026-11-29 211749" src="https://github.com/user-attachments/assets/f452d5e1-9c54-4294-979c-10006bd303da" />




## RESULT

A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.

