# Instagram Profile Scraper

Turn a list of Instagram usernames into clean lead and research data: followers, bio, public email, public phone, business category, website and HD profile picture for every profile. No Instagram login, no cookies, no API key.

[![Watch the demo on YouTube](https://img.youtube.com/vi/OxAjgiX37fg/maxresdefault.jpg)](https://www.youtube.com/watch?v=OxAjgiX37fg)

**[Run it on Apify →](https://apify.com/goat255/instagram-profile-scraper)**

Trusted by over 400 users across more than 14,000 runs, rated 5 stars.

## What you get

For each username:

- **Audience numbers**: `followerCount`, `followingCount` and `mediaCount`, live at the moment of the run.
- **Contact details**: `publicEmail`, `publicPhone`, `contactPhone`, `businessContactMethod`, `address`, `city` and `zip` whenever the account publishes them.
- **Profile basics**: `fullName`, `biography`, `bioLinks`, `externalUrl`, `category`, `isVerified`, `isBusiness`.
- **Pictures**: `profilePicUrl` and the 1080x1080 `profilePicUrlHd`.
- **Activity signals**: `hasReels`, `hasVideos`, `latestReelTimestamp` and the linked `threadsUrl`.

```json
{
  "username": "example_user",
  "fullName": "Acme Co",
  "biography": "Handmade goods, shipped worldwide.",
  "followerCount": 48210,
  "followingCount": 312,
  "mediaCount": 864,
  "isVerified": false,
  "isBusiness": true,
  "category": "Shopping & retail",
  "publicEmail": "info@example.com",
  "publicPhone": "+1 555-0100",
  "externalUrl": "https://example.com",
  "city": "Springfield",
  "profilePicUrlHd": "https://example.com/avatar_hd.jpg"
}
```

## What people use it for

- B2B lead generation: collect emails and phone numbers from business profiles in your target market.
- Influencer vetting: check follower scale, verification and account type before outreach.
- CRM enrichment: add Instagram handles, bios and follower counts to the contacts you already have.
- Follower tracking: snapshot accounts on a schedule and chart their growth.

## Run it

From the Apify Console, add one or more usernames, @handles or profile URLs and press Start. Or call it from code:

```bash
curl -X POST "https://api.apify.com/v2/acts/goat255~instagram-profile-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"usernames": ["example_user", "@another_example", "https://instagram.com/one_more_example"]}'
```

## Use it from an AI agent

Works with Claude, Codex and any agent that speaks MCP or HTTP. See [AGENTS.md](AGENTS.md) for the input, output and a ready-made MCP setup.

## Pricing

Pay per profile returned, with a tiny start fee per run. Current prices are on the [Apify Store page](https://apify.com/goat255/instagram-profile-scraper).

## More actors

This page is a showcase; the actor itself runs on Apify. **[Check our profile for more such actors →](https://apify.com/goat255)**
