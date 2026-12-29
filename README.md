# RingRAG · Document retrieval with S3 and Weaviate

A Flask prototype that indexes uploaded documents and answers questions with Gemini.

```mermaid
flowchart LR
    A[POST /api/upload] --> B[S3] --> C[Split and embed] --> D[(Weaviate)]
    E[POST /api/ask] --> D --> F[Gemini]
```

## Local setup

Use an isolated test bucket and synthetic files. Update the hardcoded bucket name in [routes](app/routes/api_routes.py), [ingestion](app/services/document_service.py) and [source filtering](app/services/query_service.py). Check that the configured embedding and generation models are available in your account.

Supply `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `GOOGLE_API_KEY`, `WEAVIATE_URL` and `WEAVIATE_API_KEY` through the environment. Configure both Weaviate variables in any hosted environment before redeploying.

```sh
pip install -r app/requirements.txt
python -m flask --app app.main:create_app run
curl -F 'file=@example.txt' http://127.0.0.1:5000/api/upload
curl -H 'Content-Type: application/json' -d '{"question":"What is the deadline?","title":"example.txt"}' http://127.0.0.1:5000/api/ask
```

## Retrieval tradeoffs

A title match supplies the first matching chunk. An unmatched title falls back to the wider collection. Test this with two files containing different deadlines and a third, unknown filename. Measure wrong-source answers separately from missing answers. A title filter cannot enforce access control.

Uploads reload the bucket. Before scaling, index only changed objects, enforce document permissions before retrieval and monitor ingestion duration, retrieval misses and answer latency.
