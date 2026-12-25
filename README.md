# Kanye Quotes

This is a small Python app I built with Tkinter while learning how to work with APIs. It shows a random Kanye West quote in a speech bubble, and clicking his picture loads a new quote.

The quotes come from the free `api.kanye.rest` API. Each click sends a request with the `requests` library, reads the quote from the JSON response, and updates the canvas text.

It is a fun little project, and it was my first time connecting a desktop window to a live API.

## How to run it

You need Python and an internet connection:

```
pip install requests
python main.py
```

Keep `background.png` and `kanye.png` in the same folder as `main.py`.

Fuad Tafese — github.com/fuad-tafese-dev
