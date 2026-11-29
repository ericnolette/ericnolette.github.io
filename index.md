<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ASCII Animation</title>
<style>
  body {
    background-color: #FFFFFF; /* Set the background color to black */
  }
  .container {
    display: flex;
    justify-content: flex-start; /* sits at the left, above the data panels */
    align-items: flex-start;
  }
  .container pre {
    margin: 0 0 0 -2ch; /* the box is drawn two characters in; pull it flush with the panels */
  }
  .ascii-animation {
    font-family: monospace;
    font-size: 8px; /* Adjust the font size */
    line-height: 6px; /* Adjust the line height */
    white-space: pre;
  }
  .white {
    color: #FFFFFF;
  }
  @keyframes blink {
    0% { opacity: 1; }
    50% { opacity: 0; }
    100% { opacity: 1; }
  }
  .blink {
    animation: blink 1s infinite;
    color: #ff9933;
  }
  pre {
    font-family: monospace;
    font-size: 11px; /* Adjust the font size */
    line-height: 1.2; /* Adjust the line height */
    padding: 0px; /* Add some padding inside the border */
    display: inline-block; /* Make the pre tag size to its content */
    color: #2e37ed; /* Set the text color to iridescent blue */
    background-color: #ffffff;
    border: none; /* Add a border */
    text-align: left; /* Center the text horizontally */
  }
  .second-output {
    margin-top: 3px; /* Move the second output down by 2px */
  }
  html[data-theme="dark"] .container pre {
    color: #7C8CFF;
    background-color: transparent;
  }
  html[data-theme="dark"] .ascii-animation .white {
    color: #080F11; /* gaps match the dark background */
  }
</style>
</head>
<body>
{% include stage.html %}
<div class="stage">
<p class="stage-intro">datamachines &mdash; small machines, live data, drawn in text.</p>
<div class="stage-main">
{% include data-haul.html %}
</div>
<div class="stage-row">
<div class="stage-status">
<div class="data-caption">Fig 1. Status &mdash; DATAMACHINE-001-1</div>
<div class="container">
  <div>
    <pre>
  ┌───────────────────┐
  │               ─ x │
  ├───────────────────┤
  │                   │
  │ -> STATUS         │
  │ <span style="color: #48d597;">ONLINE</span>            │
  │ DATAMACHINE-001-1 │
  │                   │
  │ -> <span class="blink">▉</span>              │
  └───────────────────┘
    </pre>
  </div>
  <div class="ascii-animation second-output" id="ascii-animation">
    <span>▊▊▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕</span>▊▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕</span>▊▊⎕⎕⎕⎕</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊ <span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>
    <span>▊▊▊▊▊▊▊▊▊▊<span class="white">⎕⎕⎕⎕⎕⎕⎕⎕</span>▊▊▊▊</span><br>

  </div>
</div>
</div>
<div class="stage-side">
{% include home-tables.html %}
</div>
</div>
</div>
<script>
  const rows = document.querySelectorAll('.ascii-animation span');
  let indices = Array.from({length: rows.length}, () => Math.floor(Math.random() * rows[0].textContent.length));

  function animateRows() {
    rows.forEach((row, rowIndex) => {
      let content = '';
      for (let i = 0; i < row.textContent.length; i++) {
        content += (i === indices[rowIndex]) ? '<span class="white">⎕</span>' : '▊';
      }
      row.innerHTML = content;
    });
    indices = indices.map(index => (index + 1) % rows[0].textContent.length);
  }

  setInterval(animateRows, 200); // Adjust the interval for speed
</script>
</body>
</html>
