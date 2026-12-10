# OneStop Gaze Lab: Hunting vs. Gathering

An interactive web visualization of eye-tracking data that asks a simple question: **does knowing what you're looking for change how you read?**

Some reading is *gathering*: you read a news story and take in whatever it says. Some is *hunting*: you already know what you need and scan for it. In the OneStop study, 360 people read news articles while an eye tracker recorded exactly where their eyes went. Half of them saw the comprehension question before reading. This site uses that data to show what their eyes reveal.

**Live site:** [github.io/ICS484eyeTrackingVisualization](https://brookeclifton.github.io/ICS484eyeTrackingVisualization/)

## What's on the site

- **Home**: box plots comparing hunters and gatherers on reading time, accuracy and words skipped, plus a scatter plot asking whether fast readers are worse readers.
- **Hunting vs. gathering**: a hunter and a gatherer read the same paragraph side by side, replayed fixation by fixation, as an eye path or a heatmap.
- **Watch someone read**: one reader's first and second reading of the same paragraph, with fixation statistics and word-level charts of which words hold attention and which get skipped.

## How it's built

A single self-contained `index.html` written in plain HTML, CSS and JavaScript, with charts drawn as SVG. No libraries and no build step. The eye-tracking data for the four featured paragraphs is embedded in the page. Summary statistics were computed from the full OneStop trial catalog for all 360 readers.

To run it locally, open `index.html` in a browser.

## Team

A project for ICS 484 (Data Visualization) at the University of Hawaiʻi at Mānoa.

- **Brooke Clifton**: Undergraduate, Information and Computer Sciences (ICS)
- **Mia Davis**: Undergraduate, Information and Computer Sciences (ICS)
- **Joonhee Kim**: Data Science Certificate student, Information and Computer Sciences (ICS)

## Data

Preprocessing of Data: [observablehq.com](https://observablehq.com/@joonhee-kim/untitled/2)

Berzak, Y., et al. (2025). OneStop: A 360-participant English eye tracking dataset with different reading regimes. *Scientific Data*, 12, 1995. https://doi.org/10.1038/s41597-025-06272-2 (CC BY 4.0)

Texts are from the OneStopQA corpus (Guardian articles via onestopenglish.com), CC BY-SA 4.0.
