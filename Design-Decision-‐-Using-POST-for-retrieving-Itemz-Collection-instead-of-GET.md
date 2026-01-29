In OpenRose, we recently updated the way you can request multiple Itemz records from our API. Instead of using a **GET** request with a long list of IDs in the URL, you now use a **POST** request with those IDs placed inside the request body.  

At first glance, this might seem unusual — POST is often thought of as “sending” data, while GET is used for “retrieving” data. So why did we make this change? Let’s walk through the reasoning step by step.

## When Users Need Multiple Records
In many everyday scenarios, users need more than just one Itemz. For example:
- A dashboard might need to display 25 different Itemz at once.  
- A reporting tool might need hundreds of Itemz to generate a summary.  
- A bulk operation might require fetching a large set of Itemz in one go.  
- A single record contains large number of traces and so one has to retrieve multiple trace Itemz records in one go.

Instead of making separate requests for each individual Itemz, it’s far more convenient to ask for them all together. That way, your application can quickly gather everything it needs and present a complete picture to the user.

## Why One Call Is Better Than Many
Technically, you could make multiple GET requests — one for each Itemz ID. But this approach quickly becomes inefficient:
- Each request adds extra network traffic.  
- Multiple calls increase server load.  
- Response times get slower as the number of requests grows.  

By allowing you to send a list of IDs in a single request, the system can process them all at once and return the results in one response. This reduces overhead, improves performance, and makes the experience smoother for both your application and the server.

## Why We Moved From GET to POST
The old GET method required you to pass all the IDs directly in the URL, separated by commas and wrapped in parentheses. For example:

```
GET https://api.example.com/itemzcollection/(11111111-aaaa-bbbb-cccc-222222222222,33333333-dddd-eeee-ffff-444444444444,55555555-gggg-hhhh-iiii-666666666666)
```

This worked fine for a handful of IDs. But URLs have length limits, and once you started requesting larger sets, the URL became too long and requests failed.  

With POST, the IDs are sent in the request body as JSON, which avoids the URL length problem entirely:

```
POST https://api.example.com/itemzcollection/by-ids
Content-Type: application/json

[
  "11111111-aaaa-bbbb-cccc-222222222222",
  "33333333-dddd-eeee-ffff-444444444444",
  "55555555-gggg-hhhh-iiii-666666666666"
]
```

This approach is cleaner, easier to read, and much more reliable for large collections.

## Side‑by‑Side Comparison

| Method | Example Dummy URL | How IDs are sent | Limitation |
|--------|------------------|------------------|------------|
| **GET (old)** | `https://api.example.com/itemzcollection/(id1,id2,id3)` | Comma‑separated in URL | Breaks with long lists |
| **POST (new)** | `https://api.example.com/itemzcollection/by-ids` | JSON array in request body | None for large lists |

This dummy example shows exactly why the change was made:  
- **GET** was fine for small requests but unreliable for larger ones.  
- **POST** makes it possible to fetch big collections of Itemz safely and cleanly.  

## Baselining and BaselineItemzCollection
OpenRose also supports the concept of **Baselining**, which is essentially a snapshot of data at a given point in time. These snapshots contain **BaselineItemz**, and just like regular Itemz, users often need to fetch multiple BaselineItemz records together.  

Originally, the BaselineItemzCollection endpoint also used GET with comma‑separated IDs in the URL. But the same problems appeared: long URLs, truncation errors, and unreliable requests when many IDs were involved.  

To solve this, we applied the same design decision:  
- **Deprecate the old GET endpoint.**  
- **Introduce a POST endpoint** where IDs are passed in the request body as JSON.  

This ensures that whether you’re working with live Itemz or snapshot BaselineItemz, you can request large collections in a consistent, reliable way.

## How You Can Use This in Your Application
If your application currently uses the old GET endpoints, switching to POST is straightforward:
1. Replace the old GET URL with the new POST endpoint:  
   - For Itemz: `https://api.example.com/itemzcollection/by-ids`  
   - For BaselineItemz: `https://api.example.com/baselineitemzcollection/by-ids`  
2. Move your list of IDs into the request body as a JSON array.  
3. Keep your headers the same (`Content-Type: application/json`).  

That’s it — your application will now be able to fetch large sets of Itemz or BaselineItemz without running into URL length limits. By making this change, you’ll be future‑proofing your integration and ensuring smoother performance for scenarios where many records are needed at once.

## The Bottom Line
We didn’t change this just for the sake of change. We switched from GET to POST because:
- **GET couldn’t handle large requests reliably.**  
- **POST makes it possible to fetch big collections without errors.**  
- **One call is faster and cleaner than many small calls.**  
- **Consistency across Itemz and BaselineItemz endpoints** makes the API easier to use.  

This way, you can confidently request as many Itemz or BaselineItemz as you need, without worrying about URLs breaking along the way.
