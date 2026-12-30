# recapi for PHP

PHP client for the recapi recommendation API, for WordPress, Laravel, Symfony
or plain PHP sites. PHP ≥ 8.2 with the curl extension (every common host has
it), one file and no dependency.

Like recapi's Python library, it keeps each user's
**history** and sends it with every recommendation request, **batches
events** (up to 1,000 per request, an idempotency key each), **falls back to
popular items** when recapi is slow or failing, and **attributes** events on
recommended items to the recommendation that showed them (the dashboard's
clicks and conversions).

## Install

The library is on Packagist as `recapi/client`: Composer's autoloader then
loads it.

```sh
composer require recapi/client
```

Without Composer, download the one file from your recapi API and require it
(the dashboard's Set up page shows the line with your API's address):

```sh
curl -fLo recapi.php https://api.<your-domain>/sdk/php/recapi-0.4.24.php
```

```php
require_once __DIR__ . '/recapi.php';
```

Commit the file with your code, or run the line in your deploy script: a
version's URL always serves the same bytes. An older version's URL redirects
to the current file (hence `-L`; `-f` makes curl fail rather than save an
error page), and `Recapi\Client::VERSION` says which version you have.

## Hosted routing

When the base URL is `https://api.recapi.io`, allow outbound HTTPS to
`api-a.recapi.io` and `api-b.recapi.io` as well. A page's first call goes
through the shared gateway, and its answer names the servers that handle your
key. The page's next recommendations, popular lists and events go straight to
them. The events sent as a page ends open no new connection: after a single
list, they take the gateway too. After 15 seconds without a call, a
long-running worker's next call takes the gateway again. If a server is
unavailable, the client can retry through the gateway within the original
timeout. If your firewall blocks the two addresses, a page's second call may
wait up to 0.4 seconds before it takes the gateway, so allow them. Custom base
URLs keep using the specified server.

## Quick start

```php
// Use a secret key: it stays on your server. SessionStore keeps each
// visitor's history and clicks in their PHP session, from page to page. A
// session sets a cookie and stops page caching, and frameworks differ: read
// "Sessions and your framework" below before you use this on public pages.
if (session_status() === PHP_SESSION_NONE) session_start();
$recapi = new Recapi\Client('rk_sec_…', 'https://api.example.com', store: new Recapi\SessionStore());

// Describe your items (a product, an article, a video…), 1,000 per request.
// metadata is yours (up to 2 KB) and comes back with the item in every list.
// With your own product: (string) $product->id and (float) $product->price.
$recapi->upsertItems([['item_id' => 'trail-shoe', 'tags' => ['shoes'], 'metadata' => ['name' => 'Trail shoe',
    'url' => 'https://shop.example/p/trail', 'picture' => 'https://shop.example/trail.jpg', 'price' => 89, 'currency' => 'EUR']]]);

// A visitor who is not logged in keeps one id in their session; $userId is
// null until they log in.
$anonId = $_SESSION['recapi_anon'] ??= bin2hex(random_bytes(16));

// The user opened an item (level 3). Sent once the page has been served.
$recapi->track('item_4471', 'view', userId: 'user-881', anonId: $anonId);

// Recommendations for that user. If recapi is slow or failing or a limit is
// reached, this returns popular items instead ($result->fallback is true), and
// an empty list if those fail too or the key is refused (hide the slot): no
// try/catch.
// $item->why says why it is listed, safe to show anyone (docs/api.md, "Reason
// codes"): pick your own words, no label for codes you don't map.
$labels = ['for_you' => 'Picked for you', 'similar' => 'Similar items', 'next' => 'Up next',
    'bought_together' => 'Often bought together', 'trending' => 'Trending now', 'popular' => 'Popular',
    'new' => 'New'];
$result = $recapi->recommend(userId: 'user-881', anonId: $anonId, placement: 'homepage', count: 4);
foreach ($result->items as $item) {
    echo $item->itemId, ' ', $item->slot, ' ', $item->metadata['name'] ?? '', ' ', $labels[$item->why] ?? '', "\n";
}

// The user clicks a recommended item: track it as usual on the next page.
// The event carries the recommendation's id by itself (within 30 minutes of
// the display, then for 24 hours after the click).
$recapi->track('item-77', 'view', userId: 'user-881');
```

The next two calls belong elsewhere on your site. Create `$recapi` and `$anonId` there as above.

When someone logs in, and only then (a guest has no user ID, which `identify` refuses):

```php
// What they did as a guest still counts, and so do the lists they were shown.
$recapi->identify($anonId, $userId);
```

When an order is saved:

```php
// Once per product, its sizes added up. $paid is what the buyer paid for it.
$recapi->track($productId, 'purchase', userId: $userId, anonId: $anonId, value: (float) $paid, currency: 'EUR');
```

Laravel's decimal casts and many database drivers give an amount as text (`'89.00'`), which `track`
refuses with an exception: keep the `(float)` ([amounts](https://recapi.io/docs/api#paid-amounts)).
A page that reloads must not track the order again
([send each order once](https://recapi.io/docs/api#send-each-order-once)).
In a file with `declare(strict_types=1)`, also pass a whole-number user ID as text, and leave a guest's
`null`: `$userId === null ? null : (string) $userId`.

Levels follow the [recommended scale](https://recapi.io/docs/api#interaction-levels):
`'view'` (3), `'cart'` (5), `'purchase'` (10), or any integer from -10 to 10
(`track('article-9', 5, …)` for an article read to the end); 0 is an
impression. `'reject'` (-10) is an explicit "not interested": the item is never
recommended to that user again until a positive event on it. Visitors who are
not logged in: pass a stable `anonId` beside `userId`, a random id kept in
their session (`$_SESSION['recapi_anon'] ??= bin2hex(random_bytes(16))`), never
the session id itself: recapi stores the `anonId` and the dashboard shows it.

### Several rows in one call

A page with several rows (similar items, then "for you") asks for them in one
call: the history is sent once and the call is billed as one recommendation.
You get one `Recommendations` per list, in order; a list holds none of the
items of the lists before it unless `allowRepeats: true`.

```php
[$similar, $forYou] = $recapi->recommendLists([
    ['placement' => 'product', 'count' => 4, 'contextItemId' => 'item_4471'],
    ['placement' => 'for_you', 'count' => 8],
], userId: 'user-881');
```

The home page's second row, the products the visitor opened and has not
bought, is the built-in placement `Recapi\Client::RECENTLY_VIEWED`: ask it
after the first row, with nothing to set in the dashboard
(`Recapi\Client::BOUGHT_TOGETHER` is the product page's second row).

```php
[$home, $recentlyViewed] = $recapi->recommendLists([
    ['placement' => 'home', 'count' => 4],
    ['placement' => Recapi\Client::RECENTLY_VIEWED, 'count' => 4],
], userId: 'user-881');
```

## Where the history lives

PHP forgets everything between two requests, so the client keeps each user's
state in a store you choose. By default it lives for the request only.
`Recapi\SessionStore` keeps it in the visitor's session, once one is open
([Sessions and your framework](#sessions-and-your-framework)). Any other store is a class with three methods,
`get(string $key): ?string`, `set(string $key, string $value): void` and
`delete(string $key): void` (`Recapi\Store`): wrap Redis, APCu or your
framework's cache in it to share the state between devices and servers.
Have such a store expire entries about 30 days after their last write, or a Redis keeps them for ever.

A user the store doesn't know yet (a new session, another server) still gets
personalised results: the request then has no history, recapi uses the
history it keeps from that user's events and returns it with the
recommendations, and the client stores it for the next calls. If a `track()`
or an `identify()` came first, as on an item page or at login, the first
`recommend()` fetches that history (`GET /v1/users/{id}/history`, unbilled)
with half of its 1.5 s and merges it with what was tracked (after an
`identify()`, without the visitor's browsing, which is already merged here); a
failed fetch is tried again on the next call. This works for `userId` only, and only with a
secret key. A store that fails is logged and skipped: tracking and
recommendations go on.

Each user's state is a small JSON value (at most 50 weighted items, 20
recent, 200 rejections and 100 shown items), the same as the Python
library's, under `recapi:<hash of the API key>:u:<userId>` (`:a:<anonId>`
for visitors), so a test and a production key never share entries.

## Sessions and your framework

Opening a PHP session sets a cookie on the visitor's device (`PHPSESSID`). With
PHP's default settings it also answers the page with `Cache-Control: no-store,
no-cache, must-revalidate`, over any header of your own, so no CDN or page
cache can keep that page. Open one on logged-in pages and pages you don't
cache. For public pages behind a cache, the JavaScript library works behind
any cache ([Page caches](#page-caches)). This library stays for logged-in pages,
jobs and catalog writes; jobs and catalog writes need no store at all.

Set up's line leaves an open session alone. Skip it when your framework
has its own session:

**Symfony:** start Symfony's session in its place, on the pages that need one.
`session_start()` works until something else asks for that session: a form's
CSRF token then fails with "Failed to start the session: already started by
PHP", and without the guard a logged-in page raises an error in debug mode.

```php
$request->getSession()->start();
$recapi = new \Recapi\Client('rk_sec_…', 'https://api.example.com', store: new \Recapi\SessionStore());
```

**Laravel:** no session line. Laravel's sessions aren't PHP's, so one would only
add a second cookie. Keep the state in Laravel's cache, and the visitor's id in
Laravel's session: `$anonId = session()->remember('recapi_anon', fn () => bin2hex(random_bytes(16)));`

```php
$recapi = new \Recapi\Client('rk_sec_…', 'https://api.example.com', store: new class implements \Recapi\Store {
    public function get(string $key): ?string { return \Cache::get($key); }
    public function set(string $key, string $value): void { \Cache::put($key, $value, now()->addDays(30)); }
    public function delete(string $key): void { \Cache::forget($key); }
});
```

**WordPress:** no session line, on any page: Site Health reports an open session
as critical, and every page would lose your page cache. Public pages use the JavaScript library. Logged-in pages keep the state in transients, from a plugin on `init`
or later, and need no visitor id (`$anonId = null;`):

```php
$recapi = new \Recapi\Client('rk_sec_…', 'https://api.example.com', store: new class implements \Recapi\Store {
    public function get(string $key): ?string { $value = get_transient('recapi_' . md5($key)); return is_string($value) ? $value : null; }
    public function set(string $key, string $value): void { set_transient('recapi_' . md5($key), $value, 30 * DAY_IN_SECONDS); }
    public function delete(string $key): void { delete_transient('recapi_' . md5($key)); }
});
```

## When events are sent

`track()` queues the event. The queue is sent at the end of the request,
after your own shutdown functions. Under PHP-FPM and LiteSpeed the response
has gone to the browser by then (`fastcgi_finish_request()`,
`litespeed_finish_request()`), so tracking never slows a page; under Apache's
mod_php or CGI the end of the page waits for the send. An open session
is written and closed first, so the visitor's next page doesn't wait on its
lock (a destructor can no longer change it).

Each batch gets one try of at most 2 s. When it fails:

- **Purchases** (level 10) get a second try within the same 2 s, after the
  `Retry-After` delay or about half a second (from 0.4.20). It is skipped when the
  wait would leave less than 0.25 s, and for a refused key, a spent quota or a bad request.
- **Everything else** is logged and dropped, so an outage costs a page view
  one try.

A recapi outage therefore holds a PHP worker 2 s at most. One that lasts longer
still loses the purchase: the log then says `dropped 1 events at the end of the request`.

A long script (an import) sends each full batch of 1,000 at once and calls
`$recapi->flush()` at its end: it sends everything now, with retries. A
failed batch stays queued (up to 10,000 events) for the next `flush()`.

Worker runtimes (Laravel Octane, RoadRunner, queue workers) run shutdown
functions only when the process exits. Create one client per worker, not per
request (each client stays in memory, with its connection, until the process
exits), and call `flush()` after each request or job.

## Page caches

A page cache (WP Rocket, LiteSpeed Cache, your host's or a CDN's) stores a
page's HTML and serves it to every visitor, unless the page opens a PHP session
([Sessions and your framework](#sessions-and-your-framework)). A list `recommend()` rendered
into that HTML is then one visitor's list, under one recommendation id,
shown to everyone: no personalisation, no new items tried, and clicks and
experiments counted against that one list. Render the recommendations in
the browser with the JS library, or from a fragment the page cache leaves out, such as an AJAX endpoint that
calls `recommend()`, or your cache plugin's exclusion for that block. Never
cache a `recommend()` result across visitors. The dashboard's Home warns
when one recommendation id collects the events of many users ("Page
caches").

## Reference

Use `variety: 0.75, discovery: 0.25` to favor a wider mix of tags and give less-seen
items a chance. Each setting takes a value from 0 to 1 for one list in this call.
Omit either to use its saved setting. [Request limits and experiment rules](https://recapi.io/docs/api#post-v1recommendations)
still apply.

| Method | What it does |
|---|---|
| `track($itemId, $level, userId: null, anonId: null, recommendationId: null, value: null, currency: null, contextItemId: null, eventId: null)` | Updates the user's history at once and queues the event. `recommendationId` overrides the automatic attribution. `contextItemId` names the product page a visitor with neither id (no cookie consent) came from: sent only on such an event, left out when it is the item itself or an id the API would refuse. A purchase may carry `value` (what the buyer paid for the line, an int or float) and `currency` (ISO 4217, such as `'EUR'`), kept for the sales figure of a lift test. `eventId` names a purchase's line, say `'order-1001-line-1'`, so a later [refund](https://recapi.io/docs/api#refunds) can name it; without one, or with an id the API would refuse, the event gets a random one. Throws `InvalidArgumentException` for an invalid level or user, visitor or recommendation id, and for a negative or non-finite value or a currency without a value or not of three letters. An `$itemId` the API would refuse (1-256 bytes of UTF-8, no control character; null, an array or a bool too) drops the event with a log line: no exception, and the other events are sent as usual. An int, float or `Stringable` is sent as its string |
| `recommend(userId: null, anonId: null, count: 0, placement: null, tagsAny: null, tagsAll: null, exclude: null, contextItemId: null, discovery: null, variety: null)` | Returns `Recommendations` (`recommendationId`, `fallback`, `items`), each `Item` with `itemId`, `score`, `slot`, `metadata` (the array stored with the item, [Item metadata](https://recapi.io/docs/api#item-metadata), null when it has none) and `why` (its [reason code](https://recapi.io/docs/api#reason-codes)). The user's rejected items are added to `exclude`. The recommendation timeout is 1.5 s by default. A request for popular items can take another 1.5 s. On a network error, timeout, 5xx or 429 it returns popular items (`fallback` true, no id), or no item when those fail too; on a 401 or 403 no item at once. A `contextItemId` the API would refuse (an array or a bool too; an int, float or `Stringable` is sent as its string) isn't sent: you get the same popular list and a log line, with no recommendation request. Any other failure (a bad request, a reply that isn't the API's) throws |
| `recommendLists($lists, userId: null, anonId: null, exclude: null, allowRepeats: false)` | One `Recommendations` per list, in order, from one call billed as one recommendation. Each list is an array of `recommend`'s list arguments by name (`placement`, `count`, `tagsAny`, `tagsAll`, `exclude`, `contextItemId`, `discovery`, `variety`); `exclude` applies to every list. A list holds none of the items of the lists before it unless `allowRepeats`. Fails and falls back as `recommend` does, popular items asked list by list |
| `popular(count: 10, tagsAny: null, tagsAll: null)` | Popular items (`Item`, metadata and `why` included), for pages without a user. On a network error, timeout, 5xx, 429, 401 or 403: an empty list and a log line. Other failures as in `recommend` |
| `upsertItems($items, merge: false)` | Creates or replaces items (arrays with the [item fields](https://recapi.io/docs/api#put-v1itemsitem_id--secret-key)), 1,000 per request, with retries. Returns how many were stored. With `merge: true` only the fields an item has are sent and changed, the others keep their stored values (a tags-only sync keeps titles and metadata); to clear a field, replace the item or set it to `null`, which resets it to its default. Metadata merges key by key: the keys sent are set, the others kept, a key set to `null` is removed (`'metadata' => ['old_price' => null]`) and `'metadata' => null` removes them all. A bad item doesn't keep the others out: once all are sent, `Recapi\RejectedItemsError` (a `RecapiError`, code `invalid_request`) lists them in `rejected` as `[index, error]` pairs, with the count stored in `upserted` |
| `identify($anonId, $userId)` | At login: merges the visitor's history and shown items into the user's, then deletes the visitor's entry. The user's first restore from recapi then leaves that visitor's browsing out, so it doesn't count twice |
| `deleteUser($userId)` | Erases the user's events in recapi (GDPR) and their state in the store |
| `flush()` | Sends queued events now, with retries |

`new Recapi\Client($apiKey, $baseUrl, store: null, timeout: 5.0, maxBatch: 1000,
logger: null, own: false)`: `timeout` per request in seconds (recommendations and their fallback each have a
1.5 s limit, the end-of-request send 2 s), `logger` any PSR-3 logger (`error_log()` by default),
`own: true` marks every event and list as the shop's own, such as a staff member's test order
([what it leaves out](https://recapi.io/docs/concepts#cookie-banners)). Errors are
`Recapi\RecapiError` (`errorCode`, `status`, `retryAfter`, `retryable()`);
`recommend` and `popular` throw only on a bad request (another 400, 404, 413, other
3xx/4xx) or a reply that isn't the API's (`invalid_response`, such as a base URL
pointing at a web page): neither can start on a live site without a deploy. On a
network error, a timeout, a 5xx or a 429 `recommend` returns popular items, or an
empty list when `/v1/popular` fails too; on a 401 or 403 (a revoked key, a
suspended shop) an empty list at once, as `/v1/popular` would refuse the same key;
`popular` returns an empty list for all of these. Each failed call logs one line
with the API's message to `logger` or `error_log()`: a wrong key shows there, not
as an exception.

A page often takes a product id from a visitor's URL, so a crafted link can carry
an id the API would refuse (`?id[]=x` makes `$_GET['id']` an array). It throws
nowhere: `recommend` never sends such a `contextItemId` and answers with popular
items, and `track` drops that event alone. Each logs one line, which never quotes
the id. An empty or null `contextItemId` just means none.

## Errors and troubleshooting

`recommend` never throws for an outage: it returns popular items, or an empty
list on a 401 or 403, and logs one line. A bad request or a reply that isn't
the API's throws `Recapi\RecapiError` (`errorCode`, `status`); `upsertItems`
throws `Recapi\RejectedItemsError` for the items the API refused. An API
error also carries `docsUrl`, the address of its section on the errors page;
its message ends with it.

- [Errors](https://recapi.io/docs/errors): each error code, its cause and fix.
- [Troubleshooting](https://recapi.io/docs/troubleshooting): no lists yet,
  empty lists, only popular items, key errors.

## Development

The API serves `recapi.php` as it is, and its URL names `Client::VERSION`:
a change to the file needs a new `VERSION` and a new entry in
`published.json` (the Go test `TestLibraryChangesNeedANewVersion` prints it).
An older version's URL then downloads the new one, so the library's public
methods and their arguments only grow.

Tests, from the root of recapi's repository: `scripts/php.sh
sdk/php/tests/run.php` (a local `php`, else Docker, else Debian's PHP 8.2
unpacked once under `~/.cache/recapi`). They run recapi's shared test vectors
(history and client behaviour) through the real curl transport, against a
`php -S` server standing in for the API.

## Prepare a newsletter

Use a secret key in a background worker. Recapi uses the stored history for
each user. Save `$job->id` to retrieve the batch later with
`$recapi->getBatch($jobId)`. Iteration waits for the job and reads one page
at a time, starting from the first recipient.

```php
$job = $recapi->recommendBatch(['u1', 'u2'], placement: 'newsletter', count: 4);
foreach ($job as $row) {
    if ($row->status === 'ready') {
        print_r([$row->userId, $row->recommendationId, array_column($row->items, 'itemId')]);
    }
}
```

Send only `ready` rows. A batch that fails raises an error. To cancel, call
`$job->cancel()`.
