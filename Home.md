![scrappy](https://github.com/user-attachments/assets/78e48f14-45a8-427d-99ba-80f20ba018dd)
# Scrappy
Scrappy is an art scraper for muOS, with the standout feature of incorporating a fully-fledged **Skyscraper** app under the hood. This integration enables near-complete support for artwork XML layouts, allowing Scrappy to scrape, cache assets, and generate artwork using XML mixes with ease.

## Features
* Skyscraper backend (artwork XML, cached data, and many other features)
* Auto-detection of storage preferences
* Configurable app options (see config.ini)
* Simple UI (a bit cluttered at the moment)
* Support for user-created artworks (drop your XML in templates/)
* Based on LOVE2D, runs "natively"

## Caveats
* Screenscraper credentials need to be manually added to skyscraper_config.ini
* Scraping specific platforms requires modifying config.ini
* Slightly slow on the first scrape (this is expected, but worth noting)
* Artwork XMLs must output a cover, as this is what the program uses to display a preview and copy the artworks.

![image](https://github.com/user-attachments/assets/63d5b497-a420-4037-9382-e26eb89197ee)
