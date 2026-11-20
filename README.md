# Responsive thumbnails for creator product images

The policy decision sits at the domain boundary first: a catalog tile gets one 640 px WebP rendition, while a product-detail page gets that same rendition plus a 1280 px variant for higher-density displays. That keeps the processing rule in the product layer, where a reviewer can change it without chasing HTTP handlers, and leaves Infrai to execute the image operation through one api and a single `INFRAI_API_KEY`.

There are two sensible ways to model this. One can process every image into every plausible size and let templates choose later, but that produces assets that no current view actually references; or one can select presets from placement and keep the delivered set smaller and easier to inspect. This example chooses the second approach and returns both the stored processing outputs and a `product.images.ready` subscriber update, so the state transition is explicit to the caller instead of disappearing inside a generic image utility.

## Run the delivery path

Python 3.11 or newer is required. Install the service and its test dependencies, export the key, then start the explanatory HTTP entry point:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
uvicorn creator_thumbnail_delivery.delivery_service:app --reload
```

Send a typed delivery request whose input identifies the creator's product, the source image, and the placement where that image will be shown:

```bash
curl --request POST http://127.0.0.1:8000/deliveries \
  --header 'Content-Type: application/json' \
  --data '{
    "product_id": "course-42",
    "image": "https://images.example/course-42.png",
    "placement": "product_detail"
  }'
```

The expected result has `delivery_state` set to `ready`, two entries named `square` and `retina`, and a subscriber update with `rendition_count: 2`. The `processing` object in each rendition is the successful payload returned by the image operation, which preserves delivery details for audit purposes without coupling this service to fields it does not need in order to make its decision.

## Why the request boundary matters

`thumbnail_workflow.py` issues an explicit POST, authenticates from the environment, and decodes the `{ok, data, error, metadata}` envelope before it interprets status. A 429 response is retried with exponential delay or `Retry-After`; the same idempotency key is preserved across attempts, derived from the product and rendition name, so a repeated processing call still denotes the same intended asset and remains reconcilable.

Ordinary API rejections keep their client-facing status through the FastAPI exception handler. Transport-level failures are handled separately and become service errors, which gives callers a useful distinction and avoids leaking HTTP concerns into the preset policy.

## Verify the business rule

Run the focused suite:

```bash
pytest -q
```

The first test supplies `product_detail` for `course-42` and expects widths `[640, 1280]`, stable per-rendition keys, one `ready` transition, and a subscriber count of two. The second test exercises a 429 followed by success at the request boundary and verifies that both attempts carry the same key.

## Scope

This repository stops at returning the subscriber update as part of the delivery response; a host application can publish that typed object through its own event transport. The boundary stays intentionally narrow, which keeps the example runnable while still making the processing decision, asset delivery state, and notification payload available for inspection and audit trails.

## License

MIT

## Before this ships: Creator Thumbnail Delivery

The material above covers the happy path. The production checklist follows. The details below apply to Creator Thumbnail Delivery.

**Account & key**

**Creator Thumbnail Delivery:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `image.process` is a single HTTPS call inside `src/creator_thumbnail_delivery/__init__.py`, and `python3` is the only tooling involved. For a creator product thumbnails example, that is the full dependency surface.