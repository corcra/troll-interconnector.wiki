## Database (@hbbtstar)

The Twitter API is pretty rate-limited, so we're going to suck putatively-relevant data into a database first, and then perform processing (of some kind) on it.

What we have so far is: tweets, users, and ways to query on the tweet's hashtags as well as replies

We could maybe have the bot respond to POST requests, to change its focus hashtag.

A quick overview of what I'm thinking: so since the API is pretty rate-limited, but we also want to respond quickly to trending hashtags, I'm thinking of two components to this. One is an ongoing search and storage system: given a list of hashtags, the bot will continue to issue API requests at the rate limit and suck down data that we can use for training purposes.

However, the bot should also respond to trends: given a trending hashtag, it can pull down a search on a hashtag, look at the authors involved, and match them against known trolls in the database. 

## Machine Learning (@corcra, @rocketknight1)

Detecting trolls, detecting counter-trolls, connecting trolls. All in a bot's work.

### Troll-detection

*What is the measure of a Troll?*

#### Jerks like to insult people
Investigating Kaggle Detecting Insults in Social Commentary:
@corcra forked @amueller's solution: https://github.com/corcra/kaggle_insults and was last seen trying to get old sklearn code to run (that is, updating it for newer versions).

Chris Brew's (@cbrew) solution was also recommended to us: https://github.com/cbrew/Insults but nobody has looked at it yet, that can be our backup.

#### Argumentative people like to get into arguments
@rocketknight1 is possibly implementing/investigating ways to identify/quantify how prone to lengthy back-and-forths a given user is. Or I imagined that.

### Troll-inception

??

### Troll-collision