# Privacy

DiskWiper has no accounts, telemetry or analytics, and does not send any information about your drives, files or computer anywhere.

The program makes two requests to GitHub at startup:

* `api.github.com/repos/AloneBown/DiskWiper/releases/latest` - checks whether a newer release exists
* `raw.githubusercontent.com/AloneBown/DiskWiper/main/smart_db.json` - downloads the current SMART attribute database

If a newer release exists and you agree, the release zip is downloaded from GitHub and its SHA256 checksum is verified. Nothing is installed or executed automatically.

Like any web request, they expose your IP address and a `User-Agent` string to GitHub; nothing else is sent. Without network access the program works with its bundled `smart_db.json`.

Local data only: settings in `%APPDATA%\DiskWiper\config.json`.