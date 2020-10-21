The following repo comes with a [Makefile](https://github.com/yrobla/scraping-job-portals/blob/master/Makefile), so the execution is pretty simple. Just by executing:
`make run`
The scraper will collect all the information from the enabled sites, and store into a .csv file

Alternatively, it can be executed from python, and it will allow to pass parameters to control the behaviour:

`python3 source/scraper.py --help`
`usage: scraper.py [-h] [-p {indeed,linkedin}] [-o OUTFILE]`

`optional arguments:`
  `-h, --help            show this help message and exit`
  `-p {indeed,linkedin}, --portal {indeed,linkedin}`
                        `Job portal where to search. Possible values are:`
                        `indeed,linkedin.Do not pass it to do a complete scrape`
                        `of all sites (default: None)`
  `-o OUTFILE, --outfile OUTFILE`
