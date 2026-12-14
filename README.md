# HTML ⇄ Base64 Converter

## What is this?
A simple side-project of mine that can encode HTML into a base64 string, or decode a base64 string that was written in HTML

## Features
 
- **Encode** HTML to Base64 with full UTF-8 support (emoji, accents, and non-Latin scripts survive the round trip)
- **Decode** Base64 back to HTML, with a sandboxed live preview of the result
- **URL-safe** Base64 output (`-` and `_` instead of `+` and `/`, no padding)
- **Line wrapping** at 76 characters (MIME style)
- **Forgiving decoder** that accepts:
  - URL-safe Base64
  - whitespace and line breaks
  - `data:text/html;base64,...` URLs
  - input split into quoted chunks, such as `'abc' + 'def'` or `"abc","def"`
  - stray characters like quotes and commas, which are ignored and reported
- **Live mode** that converts as you type
- **Swap**, **Copy**, and **Download** buttons
- Handles large inputs (tested with 300,000+ characters)
- Light theme, responsive layout, keyboard accessible

## Contributing
 
Issues and pull requests are welcome. Please keep the project to a single file with no external dependencies.
