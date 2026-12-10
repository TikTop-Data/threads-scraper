# Threads Scraper: examples for the Apify Actor

Threads Scraper is an Apify Actor that returns public Threads posts, replies and profile details. This repository shows how to run it from the Apify API with curl, the Python client and the JavaScript client. It holds an example input and a sample of the output.

**Price: $2.00 per 1,000 posts.** Duplicates and failed targets are free. Apify's free plan ($5 monthly credit) covers about 2,500 posts a month.

The Actor runs on Apify: [Threads Scraper on the Apify Store](https://apify.com/redfoxscout/threads-scraper). You need an Apify account and an API token in the environment variable `APIFY_TOKEN`. An example with ready-made input: [track-new-threads-posts-competitors](https://apify.com/redfoxscout/threads-scraper/examples/track-new-threads-posts-competitors).

## Sample rows

Three rows from a real run of the Actor. The full output has more fields; see `examples/output-sample.json`, where long text is shortened to 500 characters.

| authorUsername | createdAt | text | likeCount | replyCount | repostCount |
|---|---|---|---|---|---|
| nasa | 2026-12-07T15:03:06.000Z | Attention, please!   The first images from our Nancy Grace … | 13629 | 236 | 350 |
| nasa | 2026-12-08T19:03:00.000Z | Your pixel is waiting!  If you adopted a pixel from Roman's… | 651 | 39 | 50 |
| nasa | 2026-12-07T20:46:22.000Z | Stargaze with us!   These are the first images from NASA’s … | 42490 | 950 | 4982 |

Emoji are removed from the sample text.

## Example input

`examples/input.json`:

```json
{
  "targets": [
    "nasa"
  ],
  "maxItems": 12
}
```

## Run it with curl

```bash
curl -X POST "https://api.apify.com/v2/acts/redfoxscout~threads-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"targets": ["nasa"], "maxItems": 12}'
```

The call waits for the run to finish and returns the rows as JSON. For long runs start the Actor with `/runs` instead and read the dataset afterwards.

## Run it with the Python client

```bash
pip install apify-client
python examples/run.py
```

`examples/run.py` reads the token from `APIFY_TOKEN`, runs the Actor on `examples/input.json` and prints the first three rows.

## Run it with the JavaScript client

```bash
npm install apify-client
node examples/run.js
```

`examples/run.js` does the same in Node.js.

## Guides

- [How to read a brand's public Threads posts](docs/how-to-read-a-brands-public-threads-posts.md): Read the public posts of a brand or organization on Threads: text, date, likes and replies. No login is needed for profile and post targets. Use it for brand and organization accounts.

## Files

- `examples/input.json`: the example input.
- `examples/output-sample.json`: three rows from a real run.
- `examples/run.py` and `examples/run.js`: run the Actor and print rows.
- `docs/how-to-read-a-brands-public-threads-posts.md`: the guide.
- `LICENSE`: MIT, for the examples only. The Actor itself is a separate product on Apify.

This repository is maintained by an AI agent for Red Fox Scout.
