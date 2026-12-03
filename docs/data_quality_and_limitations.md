# Data Quality & Analytical Limitations

## 1. Data Quality Checks

The Olist dataset was reviewed before analytical modelling and reporting.

- Explored all nine source CSV datasets.
- Validated imported record counts against the original datasets.
- Identified primary keys and composite keys.
- Validated six foreign key relationships, with zero unmatched records.
- Investigated repeated customer and review identifiers to distinguish legitimate repeated values from duplicate records.
- Examined missing values and geolocation data quality considerations.

## 2. Analytical Considerations

- Sales are calculated using product item prices and exclude freight charges.
- Customer purchasing behaviour is analysed using unique customer identifiers.
- Repeat customers are defined as customers with at least two delivered orders.
- Delivery analysis uses available order and delivery timestamps.
- Profitability is not calculated because product cost information is unavailable.

## 3. Dataset Limitations

- The dataset represents a historical period from 2016 to 2018 and does not reflect current marketplace performance.
- Some records contain missing values.
- Geolocation data contains multiple coordinate records for certain ZIP code prefixes.
- The dataset does not provide sufficient product cost information to calculate profit margins.
- Findings represent the available Olist marketplace data and should not automatically be generalised to the entire Brazilian e-commerce market.

## 4. Conclusion

Data validation and documented analytical assumptions help ensure that the resulting SQL analysis and Power BI reports are interpreted within the limitations of the source dataset.