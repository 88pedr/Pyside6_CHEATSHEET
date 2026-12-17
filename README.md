# PySide6 Cheat Sheet (HTML + PDF)

## Description
This project contains a custom PySide6 (Qt for Python 6) cheat sheet, created for quick reference while studying and developing AIdere.

The material is structured in the following formats:
- `pyside6-cheatsheet.html` (web/printable version)
- `pyside6-cheatsheet.pdf` (PDF version generated from the HTML)

The goal is to gather the main concepts, classes, and patterns used in PySide6 in a compact and practical format.

## What Was Built
The cheat sheet includes 30 sections covering:

- Installation and imports
- Minimal application (base template)
- Core PySide6 modules
- Hierarchy and concepts (`QObject`, `QWidget`, parent/child)
- Most commonly used widgets
- Common widget methods
- Layouts (`QVBoxLayout`, `QHBoxLayout`, `QGridLayout`, `QFormLayout`, etc.)
- Signals & Slots (including custom signals)
- Events (event handlers, eventFilter)
- `QMainWindow` (menu, toolbar, status bar, dock, actions)
- Dialogs and messages (`QMessageBox`, `QFileDialog`, `QInputDialog`, `QDialog`)
- Inputs and forms
- Lists, tables, and trees (`QListWidget`, `QTableWidget`, `QTreeWidget`)
- Model/View (overview and custom model example)
- Styling with QSS (Qt Style Sheets)
- Icons, images, and resources (`.qrc` / `pyside6-rcc`)
- 2D drawing with `QPainter`
- Timers and delayed tasks (`QTimer`)
- Threads and concurrency (`QThread`, `QRunnable`, `QtConcurrent`)
- Files, settings, and clipboard (`QSettings`, `QFile`, `QStandardPaths`)
- Qt Designer / `.ui` / `pyside6-uic`
- Database, networking, web, and multimedia (practical overview)
- Essential QtCore and QtGui classes
- `QApplication` and application behavior
- Useful patterns (cookbook)
- Packaging/deployment
- Common pitfalls and tips
- Quick PySide6 class map (broad overview)
- Mental model / development workflow

## How to Use
### Open the HTML Version
Open `pyside6-cheatsheet.html` in any web browser.

### Use the PDF Version
Open `pyside6-cheatsheet.pdf` for quick reference or printing.

### Regenerate the PDF (Optional)
If the HTML is updated, the PDF can be regenerated using Google Chrome/Chromium in headless mode:

## Template and References Used
### 1) Format Template (Visual Structure)
- **User-provided material:** `htmlcheatsheet.pdf` (HTML Cheatsheet, a compact reference with categories and short examples of https://web.stanford.edu).
  - Usage: inspiration for the cheat sheet format (section organization, short blocks, quick reference).

### 2) Official Technical References (PySide6/Qt Content)
- **Qt for Python 6 (Official Documentation):** https://doc.qt.io/qtforpython-6/
  - Usage: primary source for PySide6 modules, classes, concepts, and APIs.
- **Qt for Python - QtWidgets Tutorial (Basic Widgets):** https://doc.qt.io/qtforpython-6/tutorials/basictutorial/widgets.html
  - Usage: reference for widget-based application structure and base example.
- **Qt for Python - Signals and Slots:** https://doc.qt.io/qtforpython-6/tutorials/basictutorial/signals_and_slots.html
  - Usage: reference for the signals and slots mechanism.
- **Qt Widgets (Qt Module Overview):** https://doc.qt.io/qt-6/qtwidgets-index.html
  - Usage: supplementary reference on the widget ecosystem.
- **Qt Style Sheets Reference:** https://doc.qt.io/qt-6/stylesheet-reference.html
  - Usage: reference for QSS (styling) syntax and properties.

### 3) Practical Foundation Used in Development
- **User-provided PySide6 code example** (window with `QWidget`, `QLabel`, `QPushButton`, layout, and signal/slot), used as a starting point to explain and organize the content.

## Scope Notes
- PySide6 mirrors a large portion of Qt 6, which has a vast ecosystem (many modules and thousands of classes).
- This cheat sheet is designed as a practical and comprehensive reference of the most commonly used core features, rather than an exhaustive copy of the entire API.
- For complete details on method signatures, properties, and specific behaviors, consult the official Qt for Python documentation.

## Author / Context
Material created as a study and quick-reference guide to support software development with PySide6.
88pedr
