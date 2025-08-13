# Snowflake dbt Stack

A comprehensive dbt project demonstrating modern data warehouse patterns using Snowflake and the [TPCH dataset](https://docs.snowflake.com/en/user-guide/sample-data-tpch.html). This project showcases production-ready dbt patterns, advanced transformations, and Snowflake-specific features.

## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- Snowflake account with appropriate permissions
- dbt-snowflake adapter

### Setup
1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd snowflake-dbt-stack
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Install dbt packages**
   ```bash
   dbt deps
   ```

5. **Configure your profile**
   - Copy `profiles.yml.example` to `profiles.yml` (if available)
   - Update with your Snowflake credentials
   - Or configure via `~/.dbt/profiles.yml`

6. **Test connection**
   ```bash
   dbt debug
   ```

7. **Run the project**
   ```bash
   dbt seed
   dbt run
   dbt test
   ```

## 📊 Project Structure

```
├── analyses/          # Analytical SQL queries
├── assets/           # Static files and documentation
├── macros/           # Reusable SQL macros and functions
├── models/           # dbt models organized by layer
│   ├── staging/      # Raw data cleaning and basic transformations
│   ├── intermediate/ # Business logic transformations  
│   ├── marts/        # Final business-ready datasets
│   │   ├── core/     # Core business entities
│   │   └── aggregates/ # Summary and reporting tables
│   ├── ml/           # Machine learning models
│   └── utils/        # Utility models and helpers
├── seeds/            # CSV files for static data
├── snapshots/        # SCD Type 2 historical tracking
├── tests/            # Custom data tests
└── scripts/          # Python automation scripts
```

## 🎯 Key Features

### Advanced dbt Patterns
- **Layered Architecture**: Clear separation between staging, intermediate, and mart layers
- **Incremental Models**: Efficient large dataset processing
- **Snapshots**: SCD Type 2 implementation for historical tracking
- **Custom Macros**: Reusable business logic and Snowflake optimizations
- **Testing Strategy**: Comprehensive data quality tests

### Snowflake Integrations
- **External Tables**: Integration with cloud storage via dbt-external-tables
- **Custom Materializations**: Snowflake-specific optimizations
- **UDFs**: Custom functions for advanced transformations
- **Secure Views**: Data sharing and access control patterns

## 🛠 Development Tools

### dbt Packages
This project leverages powerful dbt packages:
- **[dbt-utils](https://github.com/dbt-labs/dbt-utils)**: Essential macros and tests
- **[codegen](https://github.com/dbt-labs/dbt-codegen)**: Automated code generation
- **[dbt-external-tables](https://github.com/dbt-labs/dbt-external-tables)**: External table management

### Code Generation Examples

The codegen package accelerates development by auto-generating boilerplate code.

#### Command Line Usage
```bash
# Generate source YAML
dbt run-operation generate_source --args '{"schema_name": "tpch_sf001", "database_name": "raw", "generate_columns": "true", "include_descriptions": "true"}'
```

#### IDE Usage
Paste these snippets in your IDE and click "Compile":

**Generate Source YAML**
```sql
{{
    codegen.generate_source(
        schema_name='tpch_sf001',
        database_name='raw',
        generate_columns='true',
        include_descriptions='true',
    )
}}
```

**Generate Staging Model**
```sql
{{
    codegen.generate_base_model(
        source_name='tpch',
        table_name='orders',
    )
}}
```

**Generate Model YAML (Single)**
```sql
{{ 
    codegen.generate_model_yaml(
        model_name='stg_tpch_orders'
    )
}}
```

**Generate Model YAML (Multiple)**
```sql
{{ 
    generate_models_yaml(
        model_names=[
            'stg_tpch_orders',
            'stg_tpch_parts',
            'stg_tpch_regions',
        ]
    )
}}
```

## 🧪 Testing Strategy

### Data Quality Tests
- **Schema Tests**: Unique, not_null, accepted_values, relationships
- **Custom Tests**: Business rule validation in `tests/` directory
- **dbt-utils Tests**: Advanced testing patterns
- **Freshness Tests**: Data recency validation

### Running Tests
```bash
# Run all tests
dbt test

# Run tests for specific models
dbt test --select "marts.core"

# Run tests for sources
dbt test --select "source:*"
```

## 📈 Performance Optimization

### Materialization Strategy
- **Views**: Staging models for flexibility
- **Tables**: Marts for performance
- **Incremental**: Large fact tables
- **Snapshots**: Historical tracking

### Snowflake Optimizations
- **Cluster Keys**: Applied to large tables
- **Result Caching**: Leveraged for repeated queries
- **Virtual Warehouses**: Optimized sizing per workload

## 🔄 CI/CD Integration

### dbt Cloud Integration
- Automated testing on PR
- Production deployment workflows
- Data freshness monitoring
- Documentation auto-generation

### Local Development
```bash
# Development workflow
dbt debug                 # Test connection
dbt deps                  # Install packages
dbt seed                  # Load seed data
dbt run --target dev      # Run transformations
dbt test                  # Validate data quality
dbt docs generate         # Generate documentation
dbt docs serve            # Serve documentation locally
```

## 📚 Resources

- **[dbt Documentation](https://docs.getdbt.com/)**
- **[Snowflake Documentation](https://docs.snowflake.com/)**
- **[TPCH Dataset Reference](https://docs.snowflake.com/en/user-guide/sample-data-tpch.html)**
- **[dbt Best Practices](https://docs.getdbt.com/guides/best-practices)**

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.