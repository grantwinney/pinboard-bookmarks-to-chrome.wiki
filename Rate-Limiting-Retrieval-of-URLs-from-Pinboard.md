I have to retrieve _all_ of a user's bookmarks from Pinboard in order to generate bookmarks that apply to the selected tags. This is a substantial call that grabs quite a bit of data, and so [Pinboard limits calls](https://pinboard.in/api#limits) to `/posts/all` to once every 5 minutes.

I try to honor that rate limit by doing the following:

* Check the `'local_bookmarks_last_updated'` timestamp in local storage, which is set every time the extension makes a `/posts/all` request to Pinboard.
* Compare to the current time, and if 5 minutes has not yet passed use the local bookmarks.
* If 5 minutes _has_ passed, call to `/posts/update` which returns the most recent time a bookmark was added, updated or deleted, or (upon testing it out myself) a tag is added to or removed from a bookmark. If the local timestamp is greater (later) than the date Pinboard returns, assume nothing interesting has happened and use the local bookmarks.

That should hopefully be enough. The docs suggest a _"429 Too Many Requests"_ server error could be returned. If that happens, the error handling I have in place should catch and log it.