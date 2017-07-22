# How to tell MDs from not MDs on a microblogging social network?

One of the rules of the bot is to retweet only MDs, interns or medical students already involved in clinical activities in order to reduce noise for followers.

On another account (@medecinelibre) I am following 2000 twittos. Roughly half of them are MDs.
I manually added the first 70 MDs. I manually searched for the hashtag #doctoctoc and added their authors. I already knew and followed most of them. When in doubt, I checked their profile for a statement about their profession. I also checked their account when logged in as @medecinelibre to see how many followers we shared.

I propose a scoring system to select MDs automatically among followers and add them to the bot's friends' list.

Deep learning algorithms would probably be the perfect tools for this, but I lack the time and expertise to build them.

## General rules not linked to MDity

  * don't add user with 0 status
  * don't add user with default pic

## Trust
  * scan candidate's bio for positive (increase score) or negative (decrease score) keywords
    * "médecine", "médecin", "MG", "Med gé", "généraliste"... ok it's boring let's do it for real in Python with tweepy API... 
  * Ask a close ended question to candidate in a DM. Answer is yes or no.

## WOT: Web of trust
  * If the twitto is followed by twittos already considered as MDs, twitto gets points.
  * Ask friends who follow the candidate about his MD status

## Past usage of hashtag or similar hashtags
  * increase score for each occurence of one of the hashtags
  * don't penalize for no previous usage (newcomer, beginner)
## Tweet content typical of MDs
  * URLs linking to PubMed
  * medical terms
  * 
## screen name & @username
  * contains "Dr" (French for MD), "doc" or "MD"
  * 
## peer review
Newcomers without a vast medical social network could be peer reviewed: the bot can track their replies to #doctoctoc status and check if they got likes. Likes, particularly ones from the docs list, would play in the favor to join the list. We could clearly state that inclusion in the list for newcomers depend on their peer reviewed participation in the network.

## References
[Twitter glossary](https://support.twitter.com/articles/166337#)
