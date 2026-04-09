Performed full data cleaning: removed duplicates using ROW_NUMBER partitioning on key columns like company and date.

Standardized inconsistent values: trimmed company names, unified 'Crypto' industry entries, and normalized country names like 'United States'.

Handled nulls and blanks: imputed missing industries via self-joins on company names, then deleted rows with both total and percentage layoffs null.

Converted date formats: parsed string dates to proper DATE type using STR_TO_DATE for reliable time-based analysis.

Explored top layoffs: queried highest total layoffs and percentages over 1%, filtered by funding raised.

Aggregated by dimensions: grouped total layoffs by company, industry, country, stage, and year to spot trends.

Built time series insights: created monthly aggregates with rolling cumulative totals using window functions.

