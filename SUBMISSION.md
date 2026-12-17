# Pocketbind

**Publish an eight-page pocket guide with one sheet, one slit and no online editor.**

Track: Open software

## Why this problem
A reading club can have original writing ready but no time or software to prepare a booklet. Printing pages in order makes an upside-down puzzle after folding. Pocketbind keeps the writing order separate from the physical order and shows both before anyone uses ink.

## What it does
Switch to Reading order, edit the cover and update a page. Printer view turns the top row through 180 degrees and arranges the physical slots. Enable the guides, print an A4 landscape proof or export the SVG. Save a JSON draft to edit later. A PDF proof is included for checking the arrangement.

## How it works
The editor holds eight heading/body pairs. Canvas font measurements wrap words and individual long tokens. The display maps page numbers into a fixed imposition: 5,4,3,2 above 6,7,8,1. SVG transforms rotate the upper row. A four-by-two grid uses the dimensions of A4 landscape. Only the middle segment of the horizontal crease is cut.

## Challenge and result
A heading that overflows its panel could hide another page when printed. Page limits alone do not solve this because glyphs have different widths. Text measurement marks overflow and disables the final export until the writer shortens the affected page. Malformed imports leave the current work untouched.

## Limits and next test
The browser layout and PDF export have been exercised digitally, not on a physical printer. Print one sided at actual size, turn off browser headers and check margins with a test sheet. Fold into four columns and two rows. Open flat and cut only the red middle segment. Fold lengthwise with print outside; push the short ends toward each other to open a diamond and collapse the wings into a booklet. Next: test real printers and add more paper sizes.

## Tools and attribution
The prototype runs in a browser with plain HTML, CSS and JavaScript. Its examples are synthetic. An OpenAI Dot AI agent drafted the design, application code, examples, tests, presentation materials and entry text. Playwright and Chromium exercised the local build; the silent walkthrough uses captured app states with edited timing, captions and a pointer added using Pillow and FFmpeg. No hosted AI inference, private user data or external application libraries are required at runtime.
