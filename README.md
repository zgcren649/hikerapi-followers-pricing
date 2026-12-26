# Instagram Followers API: HikerAPI Pricing, Limits, Code, and Buying Fit

If you need follower and following lists from public Instagram accounts, **HikerAPI is a strong default on price and depth**: its current chunk endpoints cost one request per page, pages usually contain about 25 users, and Standard pricing is $0.001 per request, falling to $0.0006 on Ultra. The catch is just as important: **you cannot reliably retrieve a complete follower list for a verified account**, private-account lists are unavailable, and most 4xx responses are billed.

👉 [Try HikerAPI with 100 free requests](https://hikerapi.com/p/rj3yk7q8)

Disclosure: the HikerAPI links in this article are affiliate links. You pay the same price; if you sign up and spend through one of them, I may earn a commission. The limitations below matter just as much as the price, because a cheap API is expensive if its data model cannot do your job.

## HikerAPI plans and prices

HikerAPI is prepaid and pay-as-you-go, not a monthly subscription. Your balance does not expire, and there are no recurring charges. The balances in the table are **prepaid-balance thresholds for unlocking a rate, not separate plan fees**. Once you unlock a rate and select that tier, the rate remains locked even if your balance later drops. Adding funds alone does not move you to a cheaper tier.

| Plan | Price per request | Prepaid billing | Key difference and unlock threshold | Purchase |
| --- | ---: | --- | --- | --- |
| Start | $0.02, or $20 per 1,000 | Prepaid balance | Entry tier; unlocks at a $20 balance. Best for testing, not sustained follower-list collection | [Buy or try the Start rate](https://hikerapi.com/p/rj3yk7q8) |
| Standard | $0.001, or $1 per 1,000 | Prepaid balance | Popular default; 20× cheaper per request than Start. Unlocks at a $100 balance | [Get HikerAPI Standard access](https://hikerapi.com/p/rj3yk7q8) |
| Business | $0.00069, or $0.69 per 1,000 | Prepaid balance | Unlocks at a $300 balance; includes a guaranteed 1,000,000 requests/day capacity | [Choose HikerAPI Business](https://hikerapi.com/p/rj3yk7q8) |
| Ultra | $0.0006, or $0.60 per 1,000 | Prepaid balance | Lowest listed rate; unlocks at a $599 balance; also includes a guaranteed 1,000,000 requests/day capacity | [Get HikerAPI Ultra](https://hikerapi.com/p/rj3yk7q8) |

New accounts get **100 free requests**, with no card required. That is enough to test your account types, inspect the response shape, and check pagination behavior before depositing anything. The free testing tier is also where you should discover the verified-account limitation, rather than after building a full export pipeline.

## What the HikerAPI followers endpoint actually returns

The endpoint to use is:

text
GET /v1/user/followers/chunk


For following lists, use:

text
GET /v1/user/following/chunk


Both accept a numeric `user_id`. Instagram determines the page size, but a page usually contains about 25 users. Pagination is cursor-based: pass the returned cursor as `max_id` on the next request and stop when it comes back `null`. Each page costs one request.

Do not use the retired `/v2/user/followers` endpoint. It has returned `410 Gone` since September 2026 and is not billed. The older `/v2/user/following` and GraphQL chunk routes may still work, but HikerAPI recommends the `/v1/user/.../chunk` endpoints above. A GraphQL chunk call can be billed as two requests, so the older route is not merely a cosmetic difference.

A follower list item can contain:

- `pk` and `id`
- `username` and `full_name`
- `profile_pic_url`
- `is_private` and `is_verified`
- `account_badges`

Only `pk` is guaranteed to be present. Fields whose value is `null` are omitted, which means your code should use `.get()` rather than assuming every key exists.

The list item does **not** include the follower’s follower count, following count, biography, category, or contact details. To get those, make an additional request to:

text
GET /v1/user/by/id?id=<user_id>


That profile call costs one more request and can return `follower_count`, `following_count`, `media_count`, `biography`, `is_business`, `category`, `public_email`, and `contact_phone_number`. Email and phone fields are populated only when the account publicly displays that contact information. Paying for a profile request does not make private contact details appear.

## The verified-account limit that can invalidate your project

HikerAPI’s documentation is explicit about two different restrictions:

1. **Private accounts:** follower and following lists are unavailable.
2. **Verified accounts with a blue badge:** Instagram shows only the first page of followers, up to about 50 users, and returns no cursor for another page.

HikerAPI says no endpoint can collect the complete follower list of a verified account. Following lists are different: the documentation says a verified account’s **following** list paginates normally.

This single distinction should drive your buying decision:

- Building an audience-analysis product around ordinary public creator accounts? HikerAPI fits the basic requirement.
- Planning to export all followers of major brands, celebrities, media companies, and other blue-badge accounts? It cannot deliver that, and changing providers within the same underlying Instagram constraint will not automatically solve it.
- Analyzing who verified accounts follow? That is a different endpoint and is not subject to the same followers-only pagination limitation described above.

HikerAPI’s own quick-start example resolves the username `instagram`, which is a good reminder to test with your actual target accounts. A successful first page proves that the API works; it does not prove that the account’s entire list is accessible.

## What 10,000 followers really cost

At roughly 25 users per page, 10,000 followers require about **400 page requests**, not 10,000 requests. The list-only cost is therefore small:

| Plan | About 400 pages for 10,000 followers | Additional cost for one profile request per follower |
| --- | ---: | ---: |
| Start | $8.00 | $200.00 |
| Standard | $0.40 | $10.00 |
| Business | $0.276 | $6.90 |
| Ultra | $0.24 | $6.00 |

These are arithmetic examples using the listed per-request rates and an average page size of 25. Actual page sizes and cursor behavior can change the page count. They also exclude the request needed to resolve a username to a numeric ID, and they assume you do not repeat pages or restart jobs.

The important takeaway is not that follower exports always cost $0.40. It is that **enrichment usually costs more than pagination**. Fetching one extra profile for each of 10,000 followers costs 10,000 additional requests—25 times the approximate page count for the list itself.

For most analytics products, a sensible sequence is:

1. Export only the pages you need, or stop after a defined sample size.
2. Store the follower `pk` values and list-level fields immediately.
3. Enrich only accounts that pass a filter, such as business accounts, a follower-count threshold obtained another way, or a sample selected for manual review.
4. Measure `meta` or billing behavior in your own integration rather than inferring cost from the target account’s displayed follower count.

## Working Python example with retries and deduplication

HikerAPI documents a two-item response structure for chunk endpoints: `[users, cursor]`. Long runs can encounter occasional `5xx` responses, so retries are part of a sensible implementation. Server errors are listed among the responses that are not charged, but you should still avoid aggressive retry loops.

This example resolves a username, pages through followers, retries server errors with backoff, and deduplicates by `pk`. That last step matters because a user can appear on two pages.

python
import time
import requests

BASE = "https://api.hikerapi.com"
HEADERS = {"x-access-key": "YOUR_API_KEY"}

def get_json(path, params=None, retries=4):
    for attempt in range(retries):
        response = requests.get(
            f"{BASE}{path}",
            params=params,
            headers=HEADERS,
            timeout=60,
        )

        if response.status_code < 500:
            response.raise_for_status()
            return response.json()

        if attempt == retries - 1:
            response.raise_for_status()

        time.sleep(2 ** attempt)

# Step 1: resolve the username to a numeric user ID.
profile = get_json(
    "/v1/user/by/username",
    params={"username": "natgeo"},
)
user_id = profile["pk"]

# Step 2: collect followers until the cursor is null.
def get_followers(user_id, max_pages=None):
    followers_by_pk = {}
    cursor = None
    page_number = 0

    while True:
        if max_pages is not None and page_number >= max_pages:
            break

        params = {"user_id": user_id}
        if cursor:
            params["max_id"] = cursor

        users, cursor = get_json(
            "/v1/user/followers/chunk",
            params=params,
        )
        page_number += 1

        for user in users:
            followers_by_pk[user["pk"]] = user

        if not cursor:
            break

    return list(followers_by_pk.values())

followers = get_followers(user_id)

for follower in followers[:20]:
    print(
        follower.get("username"),
        follower.get("full_name", ""),
        follower.get("is_verified", False),
        follower.get("is_private", False),
    )


For a paid production job, set `max_pages` to a budget limit. Without a limit, your stopping condition is Instagram returning `null` for the cursor. That is fine for ordinary complete lists, but not a substitute for cost controls.

To fetch following instead, change the path to `/v1/user/following/chunk`. To enrich a specific user, call `/v1/user/by/id` with `id` set to that user’s ID and budget one request per profile.

## Billing and retry rules worth knowing before you deposit

HikerAPI’s pricing documentation says that **200, 400, 403, and 404 responses are normally billed**, while 401, 402, 410, 422, 429, and server errors are not. The exact cost is the endpoint’s request cost; most endpoints cost one request, though some cost two or three.

For follower-list work, this means:

- A normal page costs one request.
- A not-found account can still cost money through a 404.
- A forbidden response can still cost money through a 403.
- Retired endpoints returning 410 do not bill.
- Rate-limited responses returning 429 do not bill, but repeated retries can still waste time and delay your job.

Handle 404 and 403 as terminal results for that target. Do not put them in the same retry policy as a 502 or 503. Validate usernames and user IDs before starting large jobs, and store completed cursors or checkpoints if you build multi-account collection infrastructure.

A verified user review on Software Advice reported a full scan of an account with about 1,060 followers taking 43 requests in roughly three minutes, with 89 of 90 sampled entries matching a reference list. Treat that as one reviewer’s reported test, not a service-level guarantee. It is consistent with the documented pagination model, but it should not replace your own sample against accounts you care about.

## Where HikerAPI is a better or worse buy than alternatives

The cheapest advertised request price is not always the cheapest completed dataset. Page size, returned fields, failed-request billing, and account restrictions can outweigh it.

| Option | Relevant pricing or billing detail | Practical strengths | Trade-offs |
| --- | --- | --- | --- |
| **HikerAPI** | Standard $1 per 1,000 requests; Ultra $0.60; about 25 users per follower page; 400, 403, and 404 normally billed | Follower and following chunk endpoints, broad Instagram coverage, low list-pagination cost, prepaid balance with no expiry | Verified-account follower lists stop after the first page; list items omit follower counts and bios; profile enrichment adds requests |
| **OpenHandle** | $0.0025 per live request, or $0.002 after 100,000 monthly requests; cached data can cost less | Each follower includes its own follower, following, and post counts, reducing enrichment calls; errors and invalid requests are not billed; 100 free live requests | A confirmed not-found is treated as an answer and billed; you still need to check its current behavior on your target accounts |
| **HandleHaul** | 25 rows per page for 1 credit; roughly $0.073 to $0.044 per 1,000 rows across listed Starter-monthly to Pro-yearly plans; failed calls are free | Private-account and not-found calls are not billed; SDK iteration is straightforward; suitable when clean failure billing matters | Handle lookups can add a credit when a handle has not been resolved in the past 7 days; list order is not promised |
| **Instagapi** | One quota request per page, with up to 50 followers per call; error billing varies by status | A larger documented maximum per call can mean fewer page requests; clear endpoint-level quota documentation | Private-profile 403 and not-found 404 responses cost one request; validation 400 also costs one; its list endpoint is deliberately unavailable in the playground and not exposed as an MCP tool |
| **Social Fetch** | 3 credits per page; each page is a separate billed request; service failures are free | Clear lookup states (`found`, `private`, `not_found`) and an explicit `sampled` flag | Private and not-found results return as normal 200 responses and are billed; on large accounts it may return Instagram’s changing sample of roughly 50 followers rather than the full list |

Choose **OpenHandle** over HikerAPI if having each follower’s own counts directly in the list eliminates a large enrichment bill, or if free-request testing with rich profile metrics is your priority. Its cached-data prices—$0.0005 for data up to 24 hours old, $0.0001 for data up to 7 days old, and free for data up to 30 days old—also suit non-live workflows.

Choose **HandleHaul** if private and missing targets are common in your input and you do not want those outcomes billed. Its per-page credit model is simple, though comparing it with HikerAPI requires converting credits into actual plan dollars rather than comparing “1 credit” with “$1 per 1,000 requests.”

Choose **Instagapi** when 50-item calls and its surrounding endpoint behavior suit your pipeline better. Do not assume 50 items per call halves your bill in every situation: you still pay by request, and its documented error billing is less forgiving for private and missing profiles.

Social Fetch’s `sampled` flag is useful transparency. If you repeatedly see only partial samples on large accounts elsewhere, do not interpret repeated exports as a growing audience or use them to estimate new followers without deduplication and careful methodology.

## Non-price risks to consider

A third-party review from October 2026 described HikerAPI as appearing to operate using logged-in accounts, noted that no legal entity was published, and raised concerns about its company identity and review profile. It also reported wide endpoint depth—167 operations in the OpenAPI specification it examined, including legacy endpoints—and a price of $1 per 1,000 requests. The current official pricing page lists 100+ endpoints and gives explicit unlock thresholds, so use the official table above for buying calculations.

You do not need to log in with your own Instagram account to call HikerAPI; you authenticate with an API key. That protects your personal session from being blocked, but it does not make questions about a provider’s upstream infrastructure irrelevant. If your business depends on contractual accountability, data-processing terms, uptime commitments, or vendor audits, confirm those directly before making HikerAPI a single-source dependency.

The same applies to procurement compliance. Do not assume SOC 2 or ISO 27001 certification merely because an API is popular. If those certifications are required, request current documentation and a legal contracting entity before loading a large prepaid balance.

## A sensible way to buy

Start with the **100 free requests** and run three tests using the code above:

1. An ordinary public, non-verified creator account, to check whether cursors continue and how many pages you get.
2. A verified account, to confirm that your use case can live with the first-page-only followers restriction.
3. A private and a nonexistent username, so you can observe the real responses and understand their billing impact.

Then calculate your cost from **pages plus enrichment calls plus expected billable failures**, not from the headline price alone.

If your targets are mostly ordinary public accounts and you mainly need usernames, IDs, names, verification flags, and pagination, HikerAPI’s Standard rate is hard to beat for list collection. Standard unlocks at a $100 prepaid balance and remains available after the balance is spent down; you do not need to keep $100 sitting in the account. Start at $20 only makes sense for light testing or small volumes, because its $20-per-1,000 rate makes sustained collection 20 times more expensive than Standard.

👉 [Create a HikerAPI account and test with free requests](https://hikerapi.com/p/rj3yk7q8)

For a production rollout, buy with a page budget and an enrichment budget separately. The most common way to overpay is not follower pagination—it is quietly turning a 400-page list job into a 10,400-request profile job.
