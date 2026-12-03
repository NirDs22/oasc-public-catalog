# OASC public catalog

`catalog.json` publishes the ordered route IDs used by compatible browser clients. It contains no request text, credentials, or local usage database. `schema` identifies the format, `updated` is a UTC timestamp, and `routes` lists enabled IDs in preference order. An empty list disables all routes.

The initial list reflects the existing Arc Companion browser integration: APIsFreeLLM is the only listed route present in the latest available OASC text ranking; the remaining OVH routes retain the integration's previous fallback order and are not claimed to have current measured rankings. Availability can change. The monthly OASC maintenance task is configured to refresh this catalog after reviewing route evidence and to report failures; no scheduled publication has yet been verified.

Clients must validate the document and restrict routes to known, reviewed endpoints. They can retain the last valid catalog when offline. This public snapshot does not synchronize runtime quotas or health between installations.
