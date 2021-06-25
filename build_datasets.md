[build_datasets.ipynb](https://github.com/shortlikeafox/tiger-millionaire/blob/master/event_scraper/build_datasets.ipynb)

# Usage
This notebook builds our datasources.  It updates completed events and it adds new events.  There are some variables that need to be set to get this notebook to work as expected.  All of these variables are in the 4th cell.

* `is_upcoming`:  `True` if we are updating an event that hasn't occurred yet. 
* `is_most_recent`: `True` if we are updating an event that just occurred for the first time.
* `f`: Web address of the event we are concerned with on ufcstats.com.  For example: `http://ufcstats.com/event-details/a1d6b308781aa2f5`
* `upcoming_odds_page`: Page from bestfightodds.com that contains the odds for the event.  For example: `https://www.bestfightodds.com/events/ufc-fight-night-190-gane-vs-volkov-2109`

The actual behind-the-scenes for the scraper is super ugly.  If it ever breaks in any considerable way I'll probably just scrap it and rewrite it.

# Dependencies
* [get_rankings.ipynb](https://github.com/shortlikeafox/tiger-millionaire/wiki/get_rankings)
* [combine_odds_and_completed_events.ipynb](https://github.com/shortlikeafox/tiger-millionaire/wiki/combine_odds_and_completed_events)

# Output
Depending on how the variables set these files may be changed:
* [ufc-master.csv](https://github.com/shortlikeafox/tiger-millionaire/wiki/ufc-master)
* [most-recent-event.csv](https://github.com/shortlikeafox/tiger-millionaire/wiki/most-recent-event)
* [upcoming-event.csv](https://github.com/shortlikeafox/tiger-millionaire/wiki/upcoming-event)