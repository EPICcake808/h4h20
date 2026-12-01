# h4h20 · Announcement form prototype

This early Flask project contains a one-field announcement form. From a local copy of the repository, open [temp.html](temp.html) in a browser to preview the text box and **Post announcement** button.

The form sends the `message` field to `POST /sent`. The [Flask app](main.py) defines only `GET /`, which looks for `temp.html` in Flask’s default `static/` directory. The HTML file is at the repository root, so the Flask route returns 404 with the current layout. The submission endpoint and message storage are unimplemented.
