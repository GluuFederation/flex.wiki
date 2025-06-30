# SQL Client Backend REST Endpoints

## Database Exploration

```
GET /api/v1/sql/client/tables
- Purpose: List Databases
- Response: {
  "databases": ["mydb", "testdb", "analytics"]}

GET /api/v1/db/tables
- Purpose: Get tables in database
- Response: { tables: [{ name, type, columns: [{ name, type, isNullable, etc }] }], ... }

GET /api/v1/db/schema/tables/:tableName
- Purpose: Get detailed info about a specific table
- Response: { name, columns: [{ name, type, isPrimaryKey, isNullable, defaultValue, etc }], indexes, foreignKeys }

GET /api/v1/db/data/tables/:tableName
- Purpose: Get sample data from a table
- Query Params: limit (default 100), offset (default 0)
- Response: { columns: [names], rows: [values], totalCount }
```