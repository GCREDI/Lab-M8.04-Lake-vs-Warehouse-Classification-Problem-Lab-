# Lake vs Warehouse Classification

| Dataset | Storage Type | Zone | Schema Strategy | Ingestion Type | Reasoning |
|---------|--------------|------|----------------|---------------|-----------|
| Application logs | Data Lake | Raw → Silver | Schema-on-read | Streaming | JSON variable, exploratorio, alto volumen |
| Daily sales summary | Data Warehouse | N/A | Schema-on-write | Batch | Estructurado, dashboards, reportes |
| Raw IoT sensor data | Data Lake | Raw | Schema-on-read | Streaming | Time-series, alto volumen y velocidad |
| Customer master data | Data Warehouse | N/A | Schema-on-write | Batch | Datos estables, referencia, consistencia requerida |
| Marketing campaign results | Data Warehouse | N/A | Schema-on-write | Batch | Analítico, estructurado, reporting |
| Ad-hoc analyst extracts | Data Lake | Raw | Schema-on-read | Batch | Exploratorio, formatos variados, uso temporal |
