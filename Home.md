Welcome to the doctoctocbot wiki!

## DocTocTocBot rule

I retweet tweets containing the hashtag #doctoctoc sent by MDs who didn't block me

## Workflow

1. Search for #doctoctoc statuses
2. Determine if author of status is a MD (already in whitelist, or determine MDity & add to whitelist)
3. If author is MD and not in the stop list RT

To kickstart the bot I followed the first 100 MD manually and the white list was the friends list. The future MD list is kept "secret" to avoid basic spam and abuse and to respect the discretion of MDs who do not wish to be too easily tagged as such. For now it is a private Twitter list called "docs": that's convenient to add users to docs manually while I develop the MDity algorithms.

## Source code
### Search old tweets without 1 week or so limit
https://github.com/Jefferson-Henrique/GetOldTweets-python
### RT bot doctoctocbot is based upon
https://github.com/basti2342/retweet-bot

[[How to tell if a twitto is a MD or not|MD Or Not MD]]

Future: if RT count per 24 hours exceeds 2400 (highly unlikely in the near future), we will need a new strategy based on a full fledged Twitter app.