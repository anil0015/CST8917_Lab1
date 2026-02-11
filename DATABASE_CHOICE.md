# Database Choice

**Azure Cosmos DB (Core SQL API – Serverless)**

## Justification
Azure Cosmos DB was chosen because it stores data as JSON, which fits the Text Analyzer results perfectly. The serverless option is low-cost and works well with Azure Functions. It also has good Python support and is easy to use for this lab.

## Alternatives Considered
- **Azure Table Storage**: Cheap but limited querying and JSON support.
- **Azure SQL Database**: Requires a schema and is too complex for this use case.
- **Azure Blob Storage**: Meant for file storage, not querying structured data.

## Cost Considerations
Cosmos DB offers a free tier and serverless pricing, which makes it suitable for student projects with low usage.
