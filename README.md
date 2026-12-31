# Consumption and Product Export Preparation

The bridge between the two concrete projects. It takes the cleaned consumption dataset and the delivery product catalogue, reconciles the product names across both, and exports the two tables that feed the Power BI models.

The consumption records cover only part of the plants. A product that never appears in them was not produced at any of those plants, so its deliveries are recoded `P_A → P_A3` and `P_B1 → P_B2`. The exceptions and the limits of that inference are documented in the [Concrete Delivery pipeline](https://github.com/georgelmolina/concrete-delivery-etl-pipeline#-billing-company-an-inferred-field), where the field is built.

It is also where one specific question gets answered: **which deliveries came from a plant the consumption records do not cover.**

---

## What it does

| Input | Source |
|:--|:--|
| `consumption_dataset_ready.xlsx` | Output of the [consumption pipeline](https://github.com/georgelmolina/consumption-data-pipeline) |
| `products_years.csv` | Product catalogue of the delivery dataset |

The notebook compares the product names in both datasets, corrects the known misspellings and missing decimal points, adds the plant zone, and exports each table to CSV in a MySQL ready format.

## The product cross-check

Comparing the two catalogues produces `products_only_in_prod.xlsx`: the products that appear in deliveries and never in consumption. **27 products, across 764 delivery rows.**

The consumption records cover only part of the plants, so a product that never appears there was not produced at any of them. Those rows are therefore recoded to the plant codes that sit outside that coverage. The reasoning, the exceptions and the limits of this inference are documented in the [Concrete Delivery pipeline](https://github.com/georgelmolina/concrete-delivery-etl-pipeline#-billing-company-an-inferred-field).

This holds as long as the consumption export is complete for the plants it covers.

---

## Data

Customers and worksites are anonymised. Plant names are replaced by codes. Mix designs are regulated in Spain and nearly identical across plants, so the dosage columns carry no commercial information. Published with written permission.

## Run it

The notebooks run from `notebooks/`. Every path in `config/config.yaml` is relative to that folder, so the project works from any checkout.

```bash
pip install -r consumption_and_products_project/requirements.txt
```
