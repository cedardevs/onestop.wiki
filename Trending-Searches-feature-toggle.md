# Configuration

This feature is disabled by default. It provides an endpoint in the Search API (`/search/trending`) to identify the most recent searches being performed.

To turn it on, change the application.yml of the Search API to include:
`features.trending.search: true`

# Requirements

This feature currently requires Logstash (combined with Filebeats) configured to read the Search API logs, use a custom Grok filter, and create logstash-* indices that the Search API has read access to.