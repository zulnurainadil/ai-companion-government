AI Minister · Mobile Voice Companion (Prototype)
=================================================

A voice-first AI companion for a Ministry of Agriculture field officer.
Animated orb · press-and-hold to talk · typed input · widget responses.


HOW TO OPEN
-----------

1. Double-click "companion-mobile.html"
2. It opens in your default browser (Chrome, Edge, or Safari recommended).
3. You will see a phone mockup in the center and a list of example
   commands on the left ("Try saying...").
4. Click any phrase in the left list to see that widget appear.
   You can also type into the text field inside the phone (click the
   keyboard icon next to "Tap to talk").


USING VOICE (optional)
----------------------

The press-and-hold "Tap to talk" button uses your browser's speech
recognition. For it to work, the file must be served over a local
web server (browsers block microphone access on file:// URLs).

If you have Python 3 installed (most Macs do), open Terminal, navigate
to this folder, and run:

    python3 -m http.server 8000

Then open http://localhost:8000/companion-mobile.html in Chrome.

If voice does not work, no problem — use the clickable phrases in the
left panel instead. That is the recommended way to demo this.


WHAT TO TRY
-----------

From the left panel, click any of these to see different widgets:

  - "What's the weather today?"       (DATA widget: forecast + chart)
  - "Any pest alerts?"                (ALERT widget: urgent warning)
  - "Market prices"                   (DATA widget: price cards)
  - "Show water allocation"           (DATA widget: donut chart)
  - "Draft an advisory"               (ACTION widget: needs decision)
  - "Brief me"                        (INFO widget: daily overview)
  - "Delegate to Ahmed"               (ACTION widget: handover)

Every response widget is tagged with its type in the top-left corner:
INFO · DATA · ALERT · ACTION.


REQUIREMENTS
------------

- A modern browser: Chrome, Edge, or Safari.
- Internet connection (only to load the Inter font from Google Fonts).
- No installation needed. No account, no data leaves your machine.


QUESTIONS?
----------

This is a prototype — layout and copy may change. For voice to work
cross-browser the file needs hosting on a real URL (e.g. Netlify,
GitHub Pages). Ask the sender for the hosted link if you have one.
