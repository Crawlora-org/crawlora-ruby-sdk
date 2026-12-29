# Crawlora Ruby SDK recipes

Common patterns beyond the README. See [`operations.md`](operations.md) for the
full list of operations.

## Authentication

```ruby
# API key (most endpoints):
Crawlora.client(api_key: "live_…")

# JWT (dashboard/user endpoints). A raw token is sent as "Token <jwt>";
# pass "Bearer <jwt>" yourself to override the scheme.
Crawlora.client(jwt_token: "eyJ…")
```

Both fall back to environment variables: `CRAWLORA_API_KEY` and
`CRAWLORA_BASE_URL`.

## Reddit and Brand

Newer platforms are grouped like every other endpoint:

```ruby
posts = client.reddit.search(q: "ruby", subreddit: "programming")
post_with_metrics = client.reddit.post(id: "1v8hy3q", include_metrics: true)
comments_with_metrics = client.reddit.comments(id: "1v8hy3q", include_metrics: true, limit: 25)
brand = client.brand.retrieve(domain: "stripe.com")
```

Omit `include_metrics` for the 1-credit feed mode. Set it to `true` for the
3-credit anonymous HTML mode with public post and comment engagement metrics.

## Formula 1, BoardGameGeek, and Cricbuzz

The 1.51.0 contract adds these public platform groups. The full generated
reference is in [`operations.md`](operations.md).

```ruby
seasons = client.request("formula1-seasons")
taxonomy = client.request("boardgamegeek-taxonomy")
navigation = client.request("cricbuzz-navigation")
```

## Epic Games, Hearthstone, NHL, and Serebii

The contract now includes free-game promotions, card filters, NHL season discovery,
and Pokémon GO event listings. See [`operations.md`](operations.md) for the full
operation reference.

```ruby
promotions = client.request("epicgames-free-promotions")
filters = client.request("hearthstone-filters")
seasons = client.request("nhl-seasons")
events = client.request("serebii-pokemongo-events", category: "events.shtml")
```

## NBA and HLTV

Use the new basketball catalog/standings endpoints alongside competitive Counter-Strike rankings.

```ruby
enums = client.request("nba-enums")
standings = client.request("nba-standings")
rankings = client.request("hltv-rankings")
```

## Company Job Searches

Search public job listings directly from employer career sites:

```ruby
amazon = client.amazon_jobs.search(q: "software engineer", country: "US")
apple = client.apple_jobs.search(q: "machine learning", location: "United States")
google = client.google_jobs.search(q: "data scientist", location: "Singapore")
meta = client.meta_jobs.search(q: "product manager", is_remote_only: true)
tesla = client.tesla_jobs.list(query: "manufacturing", location: "Texas")
```

## Threads Public Lookups

```ruby
profile = client.threads.profile(username: "zuck")
post = client.threads.post(username: "zuck", code: "DakyAavlKLZ")
results = client.threads.search(q: "openai")
posts = client.threads.profile_posts(username: "zuck")
replies = client.threads.post_replies(username: "zuck", code: "DakyAavlKLZ")
```

## Box Office Mojo Dataset

Search theatrical box-office records, fetch one title, and facet the same filter set.

```ruby
titles = client.datasets.boxofficemojo_search(q: "avatar", sort: "worldwide_desc")
avatar = client.datasets.boxofficemojo_item(title_id: "tt0499549")
years = client.datasets.boxofficemojo_facets(facet: "years_active", gross_band: "over_1b")
```

## Software, Reviews, And Market Datasets

Build a Chrome extension competitive-intelligence view without downloading the
whole catalog: create a high-adoption shortlist, load chart-ready market
metrics, watch movers, and audit permission changes or one item's history.

```ruby
extensions = client.datasets.chrome_extensions_search(q: "productivity", min_users: 10_000, sort: "users_desc", page_size: 20)
metrics = client.datasets.chrome_extensions_metrics(days: 30, limit: 10)
movers = client.datasets.chrome_extensions_trending(item_type: "extension", page_size: 20)
permission_changes = client.datasets.chrome_extensions_changes(change_type: "permissions", limit: 25)
history = client.datasets.chrome_extensions_history(id: "fjgncogppolhfdpijihbpfmeohpaadpc", limit: 90)

cities = client.datasets.numbeo_cities_search(country: "Portugal", sort: "quality_of_life_desc")
software = client.capterra.search(q: "project management")
games = client.metacritic.browse(type: "game", sort: "score")
```

## Airbnb Host Profiles

Look up a public Airbnb host, then page through their listings and guest reviews.

```ruby
host = client.airbnb.host(id: "65056940")
listings = client.airbnb.host_listings(id: "65056940", page: 1)
reviews = client.airbnb.host_reviews(id: "65056940", page: 1)
```

## Ticketmaster, MLB, And Target

```ruby
events = client.request("ticketmaster-search-events", keyword: "jazz", page: 1)
schedule = client.request("mlb-schedule", date: "2026-08-01")
filters = client.request("target-filter-options", category_id: "5xt1a")
```

## TrustMRR Verified Startup Revenues

Browse verified startup revenues and the acquisition marketplace on TrustMRR: the marketplace snapshot, the revenue leaderboard, startup detail, and categories.

```ruby
deals = client.trust_mrr.trustmrr_marketplace
board = client.trust_mrr.trustmrr_leaderboard(metric: "mrr")
startup = client.trust_mrr.trustmrr_startup(slug: "stan")
cats = client.trust_mrr.trustmrr_categories
saas = client.trust_mrr.trustmrr_category(slug: "saas")
```

## Retries and Retry-After

```ruby
Crawlora.client(
  retries: 3,
  retry_delay: 0.5,                 # exponential backoff with jitter
  max_retry_delay: 10,
  retry_statuses: [429, 503],       # override the default retryable set
  on_retry: ->(attempt, error, delay) { warn "retry #{attempt} after #{delay}s (#{error.status})" }
)
```

A custom predicate wins over the status set:

```ruby
Crawlora.client(retries: 2, retry_predicate: ->(status, _error) { status == 429 })
```

`Retry-After` (seconds or HTTP-date) is always honored, capped at
`max_retry_delay`.

## Hooks

```ruby
client = Crawlora.client(
  before_request: ->(ctx) { ctx[:headers]["X-Trace-Id"] = SecureRandom.uuid },
  after_response: ->(operation_id, status, _headers, body) {
    body.is_a?(Hash) ? body.merge("_op" => operation_id, "_status" => status) : body
  }
)
```

`before_request` receives a mutable context (`:operation`, `:method`, `:url`,
`:headers`); editing `:url`/`:headers` rewrites the outgoing request.
`after_response` may return a replacement body (return `nil` to keep it).

## Rate limiting and concurrency

```ruby
client = Crawlora.client(rate_limit: 10, max_concurrency: 4)

threads = queries.map do |q|
  Thread.new { client.bing.search(q: q) } # throttled to 10 rps / 4 in-flight
end
threads.each(&:join)
```

## Response modes

```ruby
client.request("youtube-transcript", { id: "abc" }, response_type: "text")   # String
io = client.request("bing-search", { q: "x" }, response_type: "stream")       # StringIO
io.read
```

`auto` (default) parses JSON when the response is JSON and returns text
otherwise.

## Custom transport (testing)

Inject any object responding to
`call(method:, url:, headers:, body:, timeout:)` and returning a
`Crawlora::Response`:

```ruby
fake = ->(**) { Crawlora::Response.new(200, { "content-type" => "application/json" }, '{"data":[]}') }
client = Crawlora.client(transport: fake)
```

## Etsy

```ruby
results = client.etsy.search(q: "handmade mug")
listing = client.etsy.listing(id: "4474501681")
shop = client.etsy.shop(id: "gaguatelier")
```

## Twitch And SoundCloud

```ruby
channel = client.twitch.channel(login: "caedrel")
streams = client.twitch.streams(game: "league-of-legends", limit: 20)
track = client.sound_cloud.soundcloud_track(url: "https://soundcloud.com/artist/track-name")
```

## Recipe Search in v1.53.0

Search AllRecipes through the generated client; the full endpoint contract is in [`operations.md`](operations.md).

```ruby
recipes = client.request("allrecipes-search", {"q" => "vegetarian pasta"})
```

## Racing, Golf, and Tennis in v1.53.0

The current contract includes NASCAR race schedules, PGA Tour player records, MotoGP riders, and WTA player and tournament data. See [`operations.md`](operations.md) for every operation.

```ruby
tracks = client.request("nascar-tracks")
players = client.request("wta-player-search", {"q" => "Iga Swiatek"})
```


## Additional Platform Catalogs

Yahoo Flea catalog relation lookup:

```ruby
related = client.request("yahooflea-catalog-related-catalogs", catalog_id: "catalog-id")
```


```ruby
arena_club = client.request("arenaclub-auction-wins", {})
refurbished = client.request("backmarket-categories", market: "us")
beckett = client.request("beckett-pop-report-card", master_item_id: 12345, grade_value: "10")
bunjang = client.request("bunjang-categories", {})
card_trader = client.request("cardtrader-blueprint", id: 123, game: "magic")
collectr = client.request("collectr-filters", kind: "categories")
dlsite = client.request("dlsite-genres", site: "maniax")
kream = client.request("kream-brand-products", slug: "brand-slug")
vivid_seats = client.request("vividseats-categories", category_id: "2")
auctions = client.request("yahooauctions-categories", {})
flea = client.request("yahooflea-barter-fan-favorites", q: "cards")
yuyutei = client.request("yuyutei-card", game: "ws", set: "set-id", card_id: "card-id")
```

```ruby
crunchbase = client.request("crunchbase-filters", {})
hackernews = client.request("hackernews-maxitem", {})
kworb = client.request("kworb-radio", {})
linkme = client.request("linkme-page", {})
pillar = client.request("pillar-page", {})
stan = client.request("stan-page", {})
steamcharts = client.request("steamcharts-search", q: "dota 2")
taplink = client.request("taplink-page", {})
tcdb = client.request("tcdb-card-of-the-day", {})
```
