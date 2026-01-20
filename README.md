# OpenSearch

OpenSearch deployment for Gravity platform application log indexing and analysis.

## Overview

This directory contains the OpenSearch infrastructure that works with the `api/services/opensearch-service` microservice to provide centralized logging for all Gravity services.

## Architecture

```
Gravity Services → Kafka → opensearch-service → OpenSearch → OpenSearch Dashboards
```

## Components

| Service | Port | Description |
|---------|------|-------------|
| OpenSearch | 9200 | Search/indexing engine (REST API) |
| OpenSearch | 9600 | Performance Analyzer |
| OpenSearch Dashboards | 5601 | Visualization UI |

## Quick Start

```bash
# Ensure kafka-network exists (from datalake)
docker network create datalake_kafka-network 2>/dev/null || true

# Start OpenSearch services
docker-compose up -d

# Verify OpenSearch is running
curl http://localhost:9200

# Check cluster health
curl http://localhost:9200/_cluster/health?pretty

# Access OpenSearch Dashboards
open http://localhost:5601
```

## Integration with opensearch-service

The `api/services/opensearch-service` microservice consumes logs from Kafka and indexes them into OpenSearch. Configure the service with:

```bash
# Environment variables for opensearch-service
OPENSEARCH_NODE=http://localhost:9200
OPENSEARCH_AUTH=false
ENABLE_LOG_INDEXER=true
ENABLE_EXTERNAL_LOGGING=true
```

## Index Patterns

The logging system creates daily indices:

| Log Type | Index Pattern | Retention |
|----------|---------------|-----------|
| API | `app-logs-api-YYYY.MM.DD` | 90 days |
| Communication | `app-logs-communication-YYYY.MM.DD` | 60 days |
| UX | `app-logs-ux-YYYY.MM.DD` | 180 days |
| General | `app-logs-general-YYYY.MM.DD` | 30 days |

## Configuration

### Development (Default)

- **Security**: Disabled (`DISABLE_SECURITY_PLUGIN=true`)
- **Memory**: 512MB heap (`OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m`)
- **Network**: Uses `datalake_kafka-network` for Kafka integration

### Production

For production deployment:

```yaml
environment:
  - DISABLE_SECURITY_PLUGIN=false
  - "OPENSEARCH_JAVA_OPTS=-Xms2g -Xmx2g"
```

Enable security features:
- Configure TLS certificates
- Set up authentication
- Configure role-based access control
- Increase heap size based on log volume

## Data Persistence

Data is stored in the `opensearch-data` Docker volume.

```bash
# Reset data (WARNING: deletes all indexed logs)
docker-compose down -v
docker-compose up -d
```

## Useful Commands

```bash
# List all indices
curl http://localhost:9200/_cat/indices?v

# Check index mapping
curl http://localhost:9200/app-logs-api-*/_mapping?pretty

# Search logs
curl -X GET "http://localhost:9200/app-logs-*/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": { "match": { "level": "error" } },
  "size": 10,
  "sort": [{ "@timestamp": "desc" }]
}'

# Delete old indices (older than 90 days)
curl -X DELETE "http://localhost:9200/app-logs-*-2024.01.*"
```

## Troubleshooting

### OpenSearch won't start

Check system limits:
```bash
# Increase vm.max_map_count (required for OpenSearch)
sudo sysctl -w vm.max_map_count=262144
```

### Connection refused from opensearch-service

Ensure OpenSearch is on the same Docker network:
```bash
docker network inspect datalake_kafka-network
```

### High memory usage

Adjust heap size in docker-compose.yml:
```yaml
environment:
  - "OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g"
```

## Related Documentation

- [Logging System Documentation](/api/services/opensearch-service/logging-system-docs.md)
- [opensearch-service README](/api/services/opensearch-service/README.md)
- [OpenSearch Official Docs](https://opensearch.org/docs/latest/)
