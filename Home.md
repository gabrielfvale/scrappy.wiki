![scrappy](https://github.com/user-attachments/assets/78e48f14-45a8-427d-99ba-80f20ba018dd)
# Scrappy
Scrappy is an art scraper for muOS, with the standout feature of incorporating a fully-fledged **Skyscraper** app under the hood. This integration enables near-complete support for artwork XML layouts, allowing Scrappy to scrape, cache assets, and generate artwork using XML mixes with ease.

## Features
* Skyscraper backend (artwork XML, cached data, and many other features)
* Auto-detection of storage preferences
* Auto-detection of ROM folders (based on muOS core assignments)
* Configurable app options
* Simple UI & navigation
* Support for user-created artworks (easily drop your XML in `templates/`)
* Support for `box`, `preview` and `splash` outputs
* Support for `arm64` devices with LOVE2d
* OTA updates

## Caveats
* Screenscraper credentials need to be manually added to `skyscraper_config.ini`
* First time scraping can be slow (this is expected, but worth noting)

![image](https://github.com/user-attachments/assets/3f22110f-9df0-4ee6-80f5-e83f42dd1052)
