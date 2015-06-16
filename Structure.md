*This document roughly describes the structure of the bot's function, and details how we're planning to break up this work.*

## High-level functionality

Given some seed topic/hashtag:  

1. Identify hostile and prolific contributors (_trolls_) 
2. Find pairings of ideologically opposed trolls 
3. Connect them <3

#### 1. Identifying trolls

We consider trolls to be users who:

1. Are hostile (insulting)
2. Engage in extended exchanges
3. *unknown further criteria*

We will draw on results from the Kaggle Detecting Insults in Social Commentary competition (focusing on Chris Brew's solution, looking at the blogpost from Andreas Mueller) to identify insulting tweets.

#### 2. Pairing trolls

We need to find *ideologically opposed* trolls. This is a hard and open problem.
One idea is that enemies should not share similar networks on twitter (not have many friends in common), but hate-following may complicate that.

#### 3. Connecting trolls

This is a problem of social engineering. Given two trolls we need to somehow instigate or redirect an argument so that they engage. Something like "lol @chemtrailz420 read what @jesus_is_lord1 says about this, idiot" (except, you know, good).

___

## Nuts and bolts

We need a lot of access to Twitter. Using tweepy as a python library for the twitter API.

We also need a twitter account (if only for testing the API).

@hbbtstar is creating some database magic (*insert details here*) which will provide the database on which other components will run. @corcra and @rocketnight1 will do some machine learning magics.
