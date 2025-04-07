# Styling
Axon lets you style it fully via Qt's QSS language. To get started, create a **~/.config/axon/style.qss** file - it will get loaded automatically.

## Targetable widgets
- `#MainWindow` - the entire window (`QWidget`)
- `#InputBar` - the bar you put text in (`QLineEdit`)
- `#ResultList` - list of search results (`QListWidget`)
- `#ResultList::item` - entries, overall, globally (`QWidget`)
- `#ResultList::item:selected` - the selected item (`QWidget`)
- `#ResultList::item QLabel#ResultMainText` and `#ResultList::item QLabel#ResultSubText` - text and subtext of an item (`QLabel`)
- `QScrollBar` - scrollbar (`QScrollBar`)

## Applying style
Its the same as QSS (simmilar to CSS) with the properties, like `background-color` or `border`. Refer to [Qt's QSS guide](https://doc.qt.io/qt-6/stylesheet-syntax.html) for more info.