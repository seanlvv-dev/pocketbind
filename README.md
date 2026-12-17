# Pocketbind

Publish an eight-page pocket guide with one sheet, one slit and no online editor.

## Run locally
Extract this folder first. Double-click **index.html** in a current Chrome or Edge browser. No installation, keys or server are required. To publish the demo separately, serve only index.html as a static page on an approved host. For a local HTTP preview, run the following in this folder, then open http://127.0.0.1:8000/ :

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Reproduce the example

Switch to Reading order, edit the cover and update a page. Printer view turns the top row through 180 degrees and arranges the physical slots. Enable the guides, print an A4 landscape proof or export the SVG. Save a JSON draft to edit later. A PDF proof is included for checking the arrangement.

## Implementation

The editor holds eight heading/body pairs. Canvas font measurements wrap words and individual long tokens. The display maps page numbers into a fixed imposition: 5,4,3,2 above 6,7,8,1. SVG transforms rotate the upper row. A four-by-two grid uses the dimensions of A4 landscape. Only the middle segment of the horizontal crease is cut.

All program source is in index.html. Open checks.html via the same local HTTP origin to run the logic checks. The tests use fixed expressions and an isolated frame; the main application does not execute user-supplied code. VERIFICATION.txt lists observations, assertions and demo actions. The preview is a screenshot of the application. demo.mp4 (60 seconds) is a silent, captioned walkthrough edited from real interactions in the local prototype.

## Boundaries

The browser layout and PDF export have been exercised digitally, not on a physical printer. Print one sided at actual size, turn off browser headers and check margins with a test sheet. Fold into four columns and two rows. Open flat and cut only the red middle segment. Fold lengthwise with print outside; push the short ends toward each other to open a diamond and collapse the wings into a booklet. Next: test real printers and add more paper sizes.

This build and its supporting materials were drafted by an OpenAI Dot AI agent. Human review is required. No public deployment, registration, validation by an organizer or real-world outcome is claimed.
