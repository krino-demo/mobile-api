# mobile-api

Synthetic, built to exercise [Krino](https://krinosec.com). Nothing here is real.

A matrix builds two images, `mobile-api/debian` and `mobile-api/alpine`, with the Docker that
GitHub's runners ship. Each is scanned before it is pushed, as `trivy-action`'s README shows, so
its report has no digest. Each run keeps one artefact per image, `krino-scan-debian` and
`krino-scan-alpine`. Nothing deploys.

What it exercises:

- several artefacts in one run, matched by the start of their name
- a report with no digest, which Krino must tie to the pushed image by looking up its tag and
  comparing the config digest with the report's image ID

Each job's summary records the image ID Trivy saw, the digest and config digest GHCR holds, and
which image store Docker used, since the second point depends on them.
