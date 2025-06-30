# SQL Client Backend REST Endpoints

## Database Exploration

```
GET /api/v1/persistence/databases
- Purpose: List Databases
- Response: {"databases": ["mydb", "testdb", "analytics", "jansdb"]}

GET /api/v1/persistence/tables/:databaseName
- Purpose: List tables within a specific database/schema.
- Response: {"tables": ["users", "orders", "products"]}

GET /api/v1/persistence/columns/:databaseName/:tableName
- Purpose: List columns for a specific table.
- Response: 
[
    {"name": "id", "type": "INT", "nullable": false, "primaryKey": true},
    {"name": "name", "type": "VARCHAR(255)", "nullable": true, "primaryKey": false}
]

GET /api/v1/persistence/views/:databaseName
- Purpose: List views within a specific database/schema.
- Response: {"views": ["active_users_view", "product_summary_view"]}

GET /api/v1/persistence/stored-procedures/:databaseName
- Purpose: List stored procedures within a specific database/schema.
- Response: {"stored_procedure": ["get_user_by_id", "update_product_stock"]}

GET /api/v1/persistence/data/tables/:tableName
- Purpose: Get sample data from a table
- Query Params: limit (default 100), offset (default 0)
- Response: { columns: [names], rows: [values], totalCount }

GET /api/v1/persistence/data/:tableName
- Purpose: Get sample data from a table
- Query Params: limit (default 100), offset (default 0)
- Response: { columns: [names], rows: [values], totalCount }
```

##