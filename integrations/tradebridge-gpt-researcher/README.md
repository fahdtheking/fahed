# TradeBridge GPT Researcher runtime

This folder adds a restricted research API to TradeBridge. It reuses the upstream GPT Researcher Python engine while exposing only:

- \`GET /health\`: non-sensitive liveness check.
- \`POST /v1/research\`: authenticated, bounded research job submission.
- \`GET /v1/research/{run_id}\`: authenticated status/result lookup for the current runtime instance.

The upstream FastAPI application is deliberately not started. Its report, chat, upload, file, and WebSocket routes are not exposed. OpenAPI/Swagger routes are disabled. Research ingress requires \`X-TradeBridge-Service-Key\`.

## Pinned upstream

- Repository: https://github.com/assafelovic/gpt-researcher
- Commit: \`38bfe6814ef48dd9b8787b5f851a3c18236848ef\`
- Runtime: Python 3.12
- Engine interface: \`GPTResearcher.conduct_research()\` and \`GPTResearcher.write_report()\`

The Dockerfile clones this exact commit during image build. It does not track the moving upstream \`main\` branch.

## Required Render environment

Set secrets in Render's Environment page, never in Git:

- \`TRADEBRIDGE_SERVICE_KEY\`: long random shared secret for TradeBridge-to-Render calls.
- \`TRADEBRIDGE_CALLBACK_SECRET\`: HMAC secret shared with the Hatchable callback route.
- \`OPENAI_API_KEY\`: provider key for the configured GPT Researcher models.
- \`TAVILY_API_KEY\`: web search provider key.

The Blueprint sets \`TRADEBRIDGE_CALLBACK_URL\` to the TradeBridge callback route and uses conservative limits (one concurrent job, two research iterations, three scraper workers). Provider usage may incur separate charges; Render hosting being free does not make model/search API calls free.

The defaults use \`openai:gpt-5.4-mini\` for fast, smart, and strategic steps. Change the \`FAST_LLM\`, \`SMART_LLM\`, and \`STRATEGIC_LLM\` variables only to provider/model identifiers supported by your configured GPT Researcher provider.

## API contract

\`\`\`http
POST /v1/research
X-TradeBridge-Service-Key: <server-side-secret>
Content-Type: application/json
\`\`\`

\`\`\`json
{
  "run_id": "tradebridge-run-abc12345",
  "objective": "Research Tunisian olive oil export opportunities in Germany",
  "language": "en",
  "query_domains": ["europa.eu", "trade.ec.europa.eu"]
}
\`\`\`

The endpoint responds with HTTP 202 and a run ID. The runtime performs research in a background task and POSTs a signed result to the configured TradeBridge callback URL using:

- \`X-TradeBridge-Timestamp\`
- \`X-TradeBridge-Signature\`

Signature: HMAC-SHA256 of \`timestamp + "." + exact_raw_request_body\`, hex encoded. TradeBridge must reject stale timestamps (five-minute window) and compare signatures in constant time.

Research results contain the report, source URLs, reported provider cost, duration and upstream commit. The metrics engine and strategy specialist remain TradeBridge responsibilities.

## Operational limits

- Initial Render target is the **free web plan**. Render currently lists its free web service at 0.1 CPU and 512 MB RAM. GPT Researcher may exceed these limits under real work; monitor for OOM/restarts. Upgrade only after measured tests and explicit cost approval.
- Job status is held in process memory. The callback is the durable result path, but a service restart during research can interrupt a job. A durable queue/worker and persisted retry state are required before production.
- Only one research task runs concurrently.
- Provider keys are not included. Health can pass before AI/search is configured; research will not complete until the keys are set.
- No email, WhatsApp, CRM write, publishing, purchasing, or business-contact action exists in this service.
- This is a research evidence engine, not a validated trade recommendation engine.

## Local smoke test

\`\`\`bash
docker build -t tradebridge-research-runtime .
docker run --rm -p 10000:10000 \
  -e TRADEBRIDGE_SERVICE_KEY=replace-with-local-test-secret \
  -e OPENAI_API_KEY=replace-me \
  -e TAVILY_API_KEY=replace-me \
  -e TRADEBRIDGE_CALLBACK_URL=https://example.invalid/callback \
  -e TRADEBRIDGE_CALLBACK_SECRET=replace-with-callback-secret \
  tradebridge-research-runtime
\`\`\`

Then call \`GET http://localhost:10000/health\`. Do not use placeholder keys for a real run.

## License review note

The inspected repository-level \`LICENSE\` file contains Apache License 2.0 text, while the pinned \`pyproject.toml\` metadata says \`MIT\`. This is an upstream inconsistency. Resolve the applicable license with the project maintainers/legal review before distributing a derivative package or selling a bundled copy. This runtime uses the upstream code as a separate service and preserves its exact commit reference.
