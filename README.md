# Telegram Channel Scraper - Posts, Views, Reactions & Media

Get the posts of any public Telegram channel: text, date, views, reactions, media links, forwards, replies and polls, plus exact subscribers, bio and photo, and subscriber growth over 7 and 30 days. Filter by keyword and date. No login, no API key, no phone number.

**[Run it on Apify](https://apify.com/pomlabs/telegram-channel-scraper?utm_source=github&utm_medium=readme&utm_campaign=telegram-channel-scraper)**: no install, free credit on a new Apify account.

Export the posts of any **public Telegram channel** as clean JSON: text, date, views, reactions, photo and video links, forwards, replies, link previews and polls. Get the channel's **exact subscriber count**, title, bio and photo too. Filter by **keyword** and **date range**.

**No login, no API key, no phone number, no Telegram account.** The Actor reads the public web preview that Telegram publishes for every public channel (`t.me/s/<channel>`). You pay only for posts and channels delivered. Inputs that are not public channels are listed with the reason and never charged.

## What you get

For each post:
- Post ID, link (`https://t.me/<channel>/<id>`) and date (UTC)
- Full text with line breaks, the links and hashtags inside it, and whether it was edited
- Views (number, and the text Telegram shows, like `157K`)
- Reactions: each emoji with its count, custom emoji IDs, paid Star reactions, and the total
- Media: photos, videos (with thumbnail and duration), voice notes, round videos, documents and music (title), stickers and locations, with direct links
- Forwarded from (channel name and link), reply to (post ID, author and quoted text)
- Link preview (site, title, description, image) and polls (question and options with percent)
- The post author's signature, when the channel signs posts

For each channel (optional, on by default):
- Username, title, bio, photo, verified badge
- **Exact subscriber count** (`9888462`, not just `9.89M`), plus the photo, video and link counters
- **Subscriber growth** over the last 7 and 30 days, and since our first reading of the channel. It comes from our own daily history of every channel this Actor reads, so it fills in over time (a channel read for the first time shows only today's count)

## Use cases

- **Media monitoring:** follow news, crypto and brand channels and track what they post and how many views each post gets.
- **Research and datasets:** export the full history of a channel for analysis or AI training.
- **Influencer and ad research:** compare channels by subscribers, views per post and reactions before buying an ad.
- **Keyword alerts:** run it on a schedule with a keyword and a date filter to get only new posts that mention your brand.

## Input

| Field | Type | Description |
|---|---|---|
| `channels` | array of strings | Channel usernames (`durov`), `@durov`, or links (`https://t.me/durov`, `t.me/s/durov`, `t.me/durov/570`) |
| `maxPostsPerChannel` | integer | Newest posts first; stop after this many per channel (0 = all). Default `20` |
| `dateFrom` | string | Only posts on or after this day (`YYYY-MM-DD`, UTC) |
| `dateTo` | string | Only posts on or before this day (`YYYY-MM-DD`, UTC) |
| `keyword` | string | Only posts containing these words |
| `includeChannelInfo` | boolean | One row per channel with title, bio, photo and exact subscribers. Default `true` |

```json
{
  "channels": ["durov", "https://t.me/telegram", "@bloomberg"],
  "maxPostsPerChannel": 200,
  "dateFrom": "2026-01-01",
  "keyword": "AI"
}
```

## Output

A post:

```json
{
  "type": "post",
  "channel": "durov",
  "postId": 568,
  "url": "https://t.me/durov/568",
  "date": "2026-11-21T22:48:52Z",
  "edited": false,
  "text": "You won't look professional in 2027 if your QR is unpimped.",
  "views": 1100000,
  "viewsText": "1.1M",
  "author": "Pavel Durov",
  "forwardedFrom": null,
  "replyTo": null,
  "media": [
    {"type": "video", "url": "https://cdn4.telesco.pe/file/e865fee2c6.mp4?token=...", "thumbnailUrl": "https://cdn4.telesco.pe/file/Sif7....jpg", "durationSeconds": 24, "postUrl": "https://t.me/durov/568"}
  ],
  "mediaCount": 1,
  "linkPreview": null,
  "poll": null,
  "reactions": [
    {"type": "paid_star", "count": 1820},
    {"type": "custom_emoji", "customEmojiId": "5373223594484587136", "count": 19200}
  ],
  "reactionsTotal": 32240,
  "links": [],
  "hashtags": [],
  "input": "durov",
  "status": "ok"
}
```

A channel:

```json
{
  "type": "channel",
  "channel": "telegram",
  "username": "telegram",
  "title": "Telegram News",
  "description": "The official Telegram on Telegram. Much recursion. Very Telegram. Wow.",
  "photoUrl": "https://cdn1.telesco.pe/file/....jpg",
  "verified": true,
  "subscribers": 9061349,
  "subscribersApprox": 9060000,
  "photos": 16,
  "videos": 228,
  "links": 378,
  "url": "https://t.me/telegram",
  "status": "ok"
}
```

A line that could not be read (never charged):

```json
{"type": "error", "input": "t.me/+AbCdEfGhIjK", "status": "invalid_input", "error": "Not a public channel username or t.me link (private invite links t.me/+... and joinchat cannot be read without joining)"}
```

Other statuses: `not_found` (no such public channel), `no_public_preview` (the channel exists but its owner turned the web preview off, or it is a group, a user or a bot; you still get its title and subscriber count), `no_results` (nothing matches your keyword or dates), `content_not_on_web` (a post Telegram shows only in the app, like some paid media; you get its date and views, not charged).

## Pricing

| Event | Free plan | Bronze | Silver | Gold and up |
|---|---|---|---|---|
| Post delivered | $0.001 | $0.0008 | $0.0007 | $0.0006 |
| Channel details | $0.001 | $0.001 | $0.001 | $0.001 |

No start fee. 1,000 posts cost $1 or less. Set a maximum cost per run in the Apify console, or use `maxPostsPerChannel`, and the Actor stops cleanly.

## FAQ

**Do I need a Telegram account or API keys?** No. The Actor reads only the public web pages of public channels.

**How fast is it?** About 30 posts per second. 500 posts of one channel took 17 seconds in our tests.

**Are views exact?** Telegram's web page shows views rounded (`157K`, `1.1M`); `views` is that number and `viewsText` the original text. Subscriber counts in the channel row are exact.

**Can it read private channels, groups or comments?** No. Only public channels with the web preview on. Comments live in a separate discussion group and are not on the channel page.

**How does the keyword filter work?** First it uses Telegram's own search inside the channel, which finds old posts but returns about 20 results. Then it checks the newest ~1,000 posts of the channel for your words (all words must appear, case-insensitive).

**Do media links expire?** They are Telegram CDN links with a token. Download the files soon after the run.

**Is it legal?** Web scraping is legal if you are extracting publicly available data. The Actor reads only pages that Telegram publishes for anyone without login. You are responsible for how you use the data.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~telegram-channel-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"channels": ["durov", "telegram"], "maxPostsPerChannel": 20}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/telegram-channel-scraper").call(run_input={"channels": ["durov", "telegram"], "maxPostsPerChannel": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add telegram-channel-scraper "https://mcp.apify.com?tools=pomlabs/telegram-channel-scraper" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=telegram-channel-scraper)
