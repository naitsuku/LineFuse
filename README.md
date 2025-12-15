# LineFuse

A tool for merging delimiter-separated elements.

Designed to help merge lines containing multiple elements separated by commas or semicolons, such as include paths and global defines in IDE project files.

## Usage

1. Open `index.html` in your browser
2. Select a delimiter (default: comma)
3. Paste the lines to merge into the left and right Paste Areas
4. Click the "Parse" button
5. Use checkboxes in the Diff Area to select/deselect elements
6. Click "Copy Output" to copy the result to clipboard

## Features

| Feature | Description |
|---------|-------------|
| Parse | Analyze inputs and display diff |
| Clear | Clear all |
| Select All | Select all items |
| Deselect All | Deselect all items |
| Copy Output | Copy result to clipboard |

## Supported Delimiters

- Comma `,`
- Semicolon `;`
- Colon `:`
- Pipe `|`
- Space
- Tab
- Custom (any string)

## Diff Display

- Yellow background: Exists only on left side
- Green background: Exists only on right side
- White background: Exists on both sides

Checkboxes for elements that exist on both sides are synchronized.
