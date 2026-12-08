# Explain Converter — update notice

`version.json` is the only file the Explain Converter app reads from the internet: on start (and from
«التحقق من التحديثات» in its menu) it compares `version` with its own version and, when this one is newer,
shows a red dot with a «تحميل» button that opens `url`. Nothing is sent from the app.

To announce a new version: upload it to the Drive folder, then change `version` (and the notes) here.
This repository must stay **public** so the app can read the file; it holds nothing else.
