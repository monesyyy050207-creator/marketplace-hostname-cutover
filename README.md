# A reversible marketplace hostname cutover

This example treats a DNS change like a small Next.js deployment: prepare the application state, make one visible switch, and keep the previous destination beside the result. It replaces manual dashboard edits with a Python service using Infrai's one-key REST interface.

## The workflow in code

`src/marketplace_cutover.py` models three things that need to move together:

- a seller asset with its incumbent and new destinations;
- buyer updates that name the hostname users should visit;
- an order handoff that records the destination used after cutover.

`build_cutover_plan` makes the business decision before the network call. `apply_cutover` first gets the DNS zone, adds it when the domain is new, then writes a CNAME through `zone_id`. The record uses a 60-second TTL and the returned object includes the incumbent destination as rollback data.

The client decodes `{ok, data, error, metadata}` before considering the HTTP status. Business rejections remain visible as `InfraiError`; transport and server responses are handled separately. A 429 honors `Retry-After` and uses exponential delays. Write retries use the upsert operation, so rerunning the same plan leaves one intended record.

## Try the decision locally

The focused test feeds `seller-42`, two buyers, and `order-1001` into the plan. It expects two buyer updates and an order handoff to `store.example`:

```bash
python3 -m pytest -q
```

To make the real cutover, export `INFRAI_API_KEY`, adjust the example domain and targets, then run:

```bash
export INFRAI_API_KEY="your-key"
python3 src/marketplace_cutover.py
```

The script prints the zone ID, the written record, buyer updates, order handoff, and the previous target. The API key never appears in source.

## Cutover checklist

1. Confirm the seller asset's incumbent and new targets.
2. Build the plan and inspect every buyer update.
3. Run the write with the short TTL.
4. Confirm the order handoff destination in the printed result.
5. If the application needs to return, use the saved `rollback_target`, run the same upsert with that content, and keep the short TTL while clients refresh.

## Why this shape

The entry point is deliberately application-shaped rather than a generic DNS wrapper. A Next.js developer can move the plan builder behind a route later while keeping the request boundary intact: explicit methods, bearer auth from the environment, envelope decoding, and `zone_id` for record work. There is no SDK to install; the example uses Python's standard HTTP client so the boundary stays easy to inspect.

## License

MIT

## Setting up for real use: Marketplace Hostname Cutover

Quick start is above. For a real deployment you'll also need: The details below apply to Marketplace Hostname Cutover.

**Account & key**

**Marketplace Hostname Cutover:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.
