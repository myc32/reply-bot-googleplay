# Google Play Review Reply Bot

Python + Selenium automation for publishing prepared replies to reviews in Google Play Console.

## What it does

- Connects to an already running Google Chrome instance through Chrome Remote Debugging.
- Finds reply text areas inside `review-reply` elements.
- Fills each reply with one of four predefined Russian response templates, rotating through them.
- Clicks **Publish reply** for up to 50 reviews per run.
- Continues processing if an individual review fails and prints the error.

## Requirements

- macOS (the documented launcher uses macOS paths; the Python script itself uses Selenium).
- Python 3.7+
- Google Chrome
- Selenium

Install the dependency:

```bash
python3 -m pip install selenium
```

If you use a virtual environment, activate it before installing Selenium and before running the script.

## Start Chrome

The script does not launch Chrome. It attaches to an existing Chrome session on `127.0.0.1:9222`.

Example for macOS:

```bash
open -na "Google Chrome" --args \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/selenium-profile" \
  --blink-settings=imagesEnabled=false
```

Sign in to Google Play Console in this Chrome session and open the page containing reviews that can be answered.

## Run

```bash
python3 auto_reply.py
```

Keep Chrome open while the script is running.

## Configuration

The four Russian reply templates are stored in the `answers` list in `auto_reply.py`. Edit that list to change the response text.

The script currently:
- waits up to 15 seconds for review reply text areas;
- processes at most 50 text areas per run;
- rotates through the four templates in order;
- uses the visible button text `Publish reply` to locate the publish action.

## Important

- Review the templates before running the script. Replies are published to Google Play Console; they are not drafts.
- The script responds to the review elements currently present on the opened page. It does not evaluate review sentiment or verify that a template is appropriate for each individual review.
- Google Play Console may change its page structure or button labels, which can require updating the Selenium selectors.
- Do not commit browser profiles, credentials, cookies, or other private account data.
