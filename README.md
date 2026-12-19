# ExcelPilot

An interactive Excel learning and reference guide built with HTML, CSS, and JavaScript. Explore a simulated Excel interface to learn what ribbon tools do, where to find them, and their keyboard shortcuts.

## Features

- Interactive Excel-style ribbon with clickable tools.
- Tool explanations, keyboard shortcuts, and ribbon locations.
- Search by tool name or description.
- Nine tabs: File, Home, Insert, Page Layout, Formulas, Data, Review, View, and Developer.
- Interactive worksheet grid with sample sales data and cell selection.
- Reference information for the Name Box, formula bar, sheet tabs, and status bar.
- Light and dark color schemes based on system preferences.
- Self-contained, single-file implementation with no external dependencies.

## Getting started

1. Clone or download this repository.
2. Open `Excel_Interactive_Guide.html` in a modern web browser.
3. Select a ribbon tab and click a tool to view its explanation.
4. Use the search box (Alt + Q) to find tools by name or description.
5. Click a cell, column header, row header, or other labeled interface element to explore its reference information.

No installation, build step, or server is required.

## Project structure

```text
ExcelPilot/
├── Excel_Interactive_Guide.html
└── README.md
```

## Technology stack

- HTML5 — interface and worksheet structure
- CSS3 — Excel-style layout, responsive ribbon, and theme styling
- Vanilla JavaScript — tool data, navigation, search, and interaction

## Learning scope

The guide covers common Excel features such as formatting, charts, PivotTables, formulas, data tools, worksheet views, and developer tools. It is designed as a learning reference, not a full spreadsheet editor. Ribbon buttons display explanations rather than executing the corresponding Excel commands. The worksheet contains sample data and supports cell selection; it does not calculate formulas or save workbooks.

Keyboard shortcuts are primarily for Windows Excel and may vary by version or platform. The simulated interface does not reproduce all Excel functionality.


## Contributing

Suggestions and improvements are welcome. Create a branch, make your changes, and submit a pull request. For new tools, include the tool name, icon, description, shortcut, and appropriate ribbon group.

