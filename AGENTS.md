# AGENTS.md: Instagram Profile Scraper

Guide for AI agents (Claude, Codex, any MCP or HTTP client) that need Instagram profile data.

## When to use it

Use this actor when a task needs the profile details of one or more Instagram accounts: follower counts, bios, business contact details (email, phone, address), category, website or profile pictures. Typical jobs are lead generation, influencer vetting, CRM enrichment and follower tracking. It does not post, follow or log in.

## Call it

**MCP (recommended):** add the Apify MCP server with this actor enabled:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=goat255/instagram-profile-scraper",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

**HTTP:** one synchronous call returns the rows:

```
POST https://api.apify.com/v2/acts/goat255~instagram-profile-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN
Content-Type: application/json

{"usernames": ["example_user"]}
```

## Input

| Field | Type | Default | Meaning |
|---|---|---|---|
| `usernames` | array of strings | required | Usernames, @handles or profile URLs, mixed freely |
| `concurrency` | integer | `5` | Profiles fetched in parallel (1 to 20) |
| `delayBetweenRequests` | number | `1.0` | Seconds to wait between requests |
| `proxyConfiguration` | object | residential | Leave the default on |

## Output: one row per profile

| Field | Meaning |
|---|---|
| `username`, `id`, `fullName` | Handle, numeric user id and display name |
| `biography`, `bioLinks`, `externalUrl` | Bio text, links in the bio, website |
| `followerCount`, `followingCount`, `mediaCount` | Live audience and post counts |
| `isVerified`, `isPrivate`, `isBusiness`, `category` | Account flags and business category |
| `publicEmail`, `publicPhone`, `contactPhone`, `businessContactMethod` | Contact details the account publishes |
| `address`, `city`, `zip` | Business location |
| `profilePicUrl`, `profilePicUrlHd` | Profile picture, standard and 1080x1080 |
| `hasReels`, `hasVideos`, `latestReelTimestamp`, `threadsUrl` | Activity signals and the linked Threads profile |

## Tips for agents

- Batch many usernames into one run; it is cheaper and faster than one run per name.
- Contact fields are `null` when the account does not publish them; treat `null` as "not listed", not as an error.
- `followerCount` is live, so a scheduled run gives a clean growth series.

Store page: https://apify.com/goat255/instagram-profile-scraper
