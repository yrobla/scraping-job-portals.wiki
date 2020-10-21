# Configuration

Currently this project is scraping job offers from two different portals: indeed and linkedin. It collects just remote offers from Spain. But it can be easily customizable by modifying [config.ini](https://github.com/yrobla/scraping-job-portals/blob/master/config.ini) file.
By modifying these urls, the scope and filters of the searches can be easily customized. Also, for adding new scrapers the initial URL has to be added in this file

# Folder structure

The root folder contains the initial config files, README and LICENSE, as well as the latest dataset extracted with this code.

Source code is inside the [source](https://github.com/yrobla/scraping-job-portals/tree/master/source) folder, which contains the main scrape.py programs, and a [boards](https://github.com/yrobla/scraping-job-portals/tree/master/source/boards) folder which will contain code for each web page.

Currently there is a paser for indeed (indeed.py) and linkedin (linkedin.py), and a helper.py file with functions that can be reused across all parsers.

Adding a new parser is as easy as to create the scraper into this folder, and add the related bindings to scrape.py file