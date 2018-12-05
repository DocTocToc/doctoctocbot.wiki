## "NO ?" Analyse thread for question mark

If the root of the thread contains the hashtag but no question mark:
* request web API for thread IDs after 10s for 5 mn then stop
* if status author is root author, request status with oauth API, get in_replyt_to_status_id, reconstitute the tree
* if a node contains a question mark, check that the author is the root author, check that all nodes leading to root are written by the root author, then RT the root

## "is a reply" Starting from status with non-empty in_reply_to_status_id, analyse ancestors
* query oath API for status id (value of "in_reply_to_status_id")
* if status is written by author of start tweet, repeat until in_reply_to_status_id is empty: this is the root
* if status not written by author: stop
* RT root