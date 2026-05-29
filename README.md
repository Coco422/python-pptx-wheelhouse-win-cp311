# python-pptx wheelhouse for Windows x64 Python 3.11

This repository contains an offline wheelhouse package for installing `python-pptx` on Windows 64-bit with CPython 3.11.

## File

- `python-pptx-wheelhouse-win-cp311.zip`

## Offline install

1. Download `python-pptx-wheelhouse-win-cp311.zip`.
2. Copy it to the offline Windows machine.
3. Extract the zip file.
4. Run:

```bat
py -3.11 -m pip install --no-index --find-links=pptx-wheelhouse python-pptx
```

Or:

```bat
python -m pip install --no-index --find-links=pptx-wheelhouse python-pptx
```

## Included wheels

- python-pptx 1.0.2
- lxml 6.1.1 for cp311 win_amd64
- Pillow 12.2.0 for cp311 win_amd64
- XlsxWriter 3.2.9
- typing-extensions 4.15.0
