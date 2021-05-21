## Variables
* community name: "mycommunity"
* hashtags: "#myhashtag1", "myhashtag2"
* domain name my.newdomain.com

## hashtag

Create the new #hashtag(s) in table conversation__Hashtag: "myhashtag1", "myhashtag2"

## account

Create a new account in bot__Account table, select the appropriate hashtags: "myhashtag1", "myhashtag2"

## Django Sites
* Add a Site object in sites__Site table, write down the pk (id) of the new Site object
* add this pk number to the .env file:
  * add a new site SITE_ID_X entry, for instance, if you already have 4 sites, add "SITE_ID_5" entry
  * give the value of the pk to this new SITE_ID_5 entry: if pk=7: "SITE_ID_5=7"

## Twitter login oauth
0. Sign in with the Twitter account used for website Twitter oauth login
1. Go to Twitter dev page listing your apps https://developer.twitter.com/en/apps
2. add a callback url for your my.newdomain.com https://my.newdomain.com/oauth/complete/twitter/