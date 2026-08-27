# python-calculator

A desktop calculator built with Kivy. The layout is defined in `calc.kv` (Kivy's declarative UI language), separate from the app logic in `Calculator_app.py`.

## Features

- Basic arithmetic expression input and evaluation
- Clear button to reset the field
- Fixed-size window (640x700)

## How it works

`MyRoot` (a `BoxLayout`) exposes three methods that the `.kv` file's buttons are wired to:
- `calc_symbol(symbol)` — appends a digit/operator to the display
- `clear()` — empties the display
- `result()` — evaluates the current expression and shows the result

Expression evaluation uses Python's built-in `eval()` on the display text — standard for a simple calculator like this, worth knowing if you extend it (don't feed it untrusted input).

## Setup

```bash
pip install -r requirements.txt
python "Calculator_app.py"
```

Requires Kivy — see [kivy.org](https://kivy.org) if you run into platform-specific install issues (Kivy's setup varies a bit by OS).

## License

PolyForm Noncommercial 1.0.0 — see [LICENSE](LICENSE). Free for personal, educational, and noncommercial use.
