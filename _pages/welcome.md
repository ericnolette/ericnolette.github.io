---
permalink: /
layout: home
title: Welcome
# list_title: My blog posts
---

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blinking Animation</title>
<style>
  @keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0; }
  }
  .blinking {
    animation: blink 1s infinite;
  }
</style>
</head>
<body>
<pre style="background-color: rgb(8, 15, 17);">
┌─[BOOT FLOW]───────────────────────────┐      
│                                       │      
│                                       │      
│   ┌─[SP]────────┐                     │      
│   │            │                     │      
│   │ ▊▊▊▊▊▊▊▊▊▊ │                Λ    │      
│   │ ▊▊▊▊▊▊▊▊▊▊ │               ╱ ╲   │      
│   │ ▊▊▊▊▊▊▊▊▊▊ │    ├────────────── │      
│   │ ▊▊▊▊▊▊▊▊▊▊ │               ╲ ╱   │      
│   │ ▊▊▊▊▊▊▊▊▊▊ │                     │      
└─────────────────────────────────────┘      
</pre>

{% include data-haul.html %}

{% include sun-table.html %}

</body>
</html>