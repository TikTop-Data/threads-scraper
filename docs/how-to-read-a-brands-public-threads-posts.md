# How to read a brand's public Threads posts

Read the public posts of a brand or organization on Threads: text, date, likes and replies. No login is needed for profile and post targets. Use it for brand and organization accounts.

## When to use it

Use this guide with [Threads Scraper](https://apify.com/redfoxscout/threads-scraper) when you want to do this job on a schedule or in a script instead of by hand. The repository [README](../README.md) shows how to start the Actor from curl, Python and JavaScript.

## Input

The example input is in [`examples/input.json`](../examples/input.json). These are its fields:

- `targets`: Threads usernames, profile URLs or post URLs, one per line, e.g. nasa, https://www.threads.com/@natgeo or a post link.
- `maxItems`: Stop each search after this many rows (posts, replies and profile rows).

## Steps

1. Put the brand username or profile URL in `targets`, for example `nasa`.
2. Set `maxItems` to the number of posts to read.
3. Set `onlyNewPosts` to true with a `monitorName` to get only posts you have not seen on later runs.
4. Schedule the Actor in the Apify Console with the same input to follow the account over time.
5. Export the dataset and sort on `likeCount` or `replyCount` to see which posts drew the most response.

## Output

Each row has more fields than these columns; see `examples/output-sample.json` in the repository for a full row. Three rows from a real run:

| authorUsername | createdAt | text | likeCount | replyCount | url |
|---|---|---|---|---|---|
| nasa | 2026-12-07T15:03:06.000Z | Attention, please!   The first images from our Nancy Grace … | 13629 | 236 | https://www.threads.com/@nasa/post/DgptMiuCZ1h |
| nasa | 2026-12-08T19:03:00.000Z | Your pixel is waiting!  If you adopted a pixel from Roman's… | 651 | 39 | https://www.threads.com/@nasa/post/DgstceFn-sJ |
| nasa | 2026-12-07T20:46:22.000Z | Stargaze with us!   These are the first images from NASA’s … | 42490 | 950 | https://www.threads.com/@nasa/post/DgqUeutEh_9 |

Emoji are removed from the sample text.

**Price: $2.00 per 1,000 posts.** Duplicates and failed targets are free. Apify's free plan ($5 monthly credit) covers about 2,500 posts a month.

Actor: [Threads Scraper on the Apify Store](https://apify.com/redfoxscout/threads-scraper). Back to the [repository README](../README.md).
