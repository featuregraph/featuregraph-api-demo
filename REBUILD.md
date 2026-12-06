# Rebuild handoff: API client notebooks

This repo is a client; it does not build or deploy the hosted FeatureGraph API. Use a clean Python venv, install `requirements.txt`, and use that interpreter as the notebook kernel. Read [the API reference](featuregraph-api-usage.md). For a live test create a private ignored `.env` from `.env.example` as described in README and obtain the authorized key separately.

Run `featuregraph_api_starter.ipynb` top to bottom. Confirm the dataset listing, expected response schema and response counts for each requested smoothing window. The comparison notebook additionally needs the Synthefy key and live Nori service; run it only when authorized and keep it separate from an offline verification. The two keys are independent. Do not persist credentials in notebooks, outputs or commits.

If the hosted endpoint is unavailable, report the notebook as blocked on the service; rebuilding client code cannot restore it. The server's source and deployment recipe are maintained separately. Do not silently change endpoints or substitute a cached output for a live run.
