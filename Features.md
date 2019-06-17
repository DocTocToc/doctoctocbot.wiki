## Protected accounts
Follow protected account answering to #d questions, copy the answer and add to the thread so that everyone can read it.

## Repost unanswered tweets
Check #d for numbers of answers, repost as a quote if no answer (1h, 12h, 24h)

## Follow up

"A follow-up survey sent to users creating original presentations 1 week after going live may be a potential option for the platform to gain this data."[1] The bot should probably try to ask creators of presentations for a follow-up.

## Add spam accounts to block/mute list
Give users the option to automatically add accounts from the spam list to their block or mute list.

## Track mutiple hashtags and manage multiple Twitter accounts
Twitter rules state that
    
> The default access level allows up to 400 track keywords, 5,000 follow userids and 25 0.1-360 degree location boxes. If you need elevated access to the Streaming API, please use the enterprise streaming API, PowerTrack.

Codebase will be able to handle multiple accounts tracking multiple hashtags (up to 400 per stream).

>Retweet limits will be 300 per 3 hours window.
Requests / 3-hour window 	300* per user; 300* per app
>Please note - The 300 per 3 hours is a combined limit with the POST statuses/update endpoint. You can only post 300 Tweets or Retweets during a 3 hour period.

Retweet rate limit of 300 per 3 hours is a per user (aka per account handled) limit.

[1]: Muse, Evan D., Job G. Godino, Jessa F. Netting, James F. Alexander, Helen J. Moran, and Eric J. Topol. “From Second to Hundredth Opinion in Medicine: A Global Consultation Platform for Physicians.” Npj Digital Medicine 1, no. 1 (October 9, 2018): 55. https://doi.org/10.1038/s41746-018-0064-y.