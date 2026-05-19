# Canvas LMS Widget — Interactive Learning Check

A lightweight, embeddable quiz widget built with vanilla HTML, CSS, and JavaScript. Designed to be hosted on GitHub Pages and embedded into Canvas LMS course pages via iframe.

## What it does

- Presents multiple-choice questions with immediate formative feedback
- Tracks score and displays a results summary with a progress ring
- Fully self-contained — no frameworks, no dependencies, no external data calls
- Accessible: keyboard-navigable, sufficient colour contrast, semantic HTML structure

## How to embed in Canvas

Once hosted on GitHub Pages, paste the following into any Canvas page using the **HTML source editor** (the `<>` button in the Rich Content Editor):

```html
<iframe 
  src="https://laulemr.github.io/widget/" 
  width="100%" 
  height="620" 
  style="border:none; border-radius:12px;">
</iframe>
```

Adjust the `height` value as needed for your content.

## How to customize

Open `index.html` and edit the `questions` array near the bottom of the `<script>` block:

```javascript
const questions = [
  {
    q: "Your question text here?",
    options: ["Option A", "Option B", "Option C", "Option D"],
    answer: 0,         // index of the correct option (0 = A, 1 = B, etc.)
    feedback: "Explanation shown after the learner answers."
  },
  // add more question objects as needed
];
```

You can also update the widget title and topic label in the `.widget-header` section of the HTML.

## Enabling GitHub Pages

1. Go to **Settings → Pages** in this repository
2. Under *Source*, select **Deploy from a branch**
3. Choose **main** branch, **/ (root)** folder
4. Save — your site will be live at `https://laulemr.github.io/widget/` within a few minutes

## Built by

Laura L. Velazquez (PhD)  
Instructional Designer, Centre for Teaching and Learning  
University of Alberta
