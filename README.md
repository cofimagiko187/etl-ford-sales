# Ford Vehicle Sales & Valuation — ETL & Data Warehouse Project

**ETL pipeline, data warehouse (constellation schema), and BI analysis for Ford vehicle sales & valuation.**  
Built with SSIS (Visual Studio), SQL Server, and Power BI — using CSV input data.

---

## Project summary

This project ingests vehicle and sales CSV files, transforms and loads them into a SQL Server data warehouse using SSIS, and provides Power BI dashboards for business reporting.  
Primary goals: analyze model sales performance and vehicle value retention (market MMR vs actual selling price).

---

## Business questions

- Which Ford models achieve the highest sales volume over time?  
- Which demographic groups buy which vehicle types (SUV, sedan, pickup, etc.)?  
- How do vehicle age and mileage affect the difference between market MMR and selling price?  
- Which U.S. states best retain vehicle value?

---

## Data sources

- CSV files: `Customer`, `Vehicle`, `Seller`, `Location`, `cars_sales` (transactions)  
- Counts (approx.): `cars_sales` — 94,001 transactions; `Customer` — 94,001 customers  
- Backup of DW (SQL Server): `DW-DB-ProdajaFord.bak` (included)

---

## Data warehouse design

**Schema type:** Constellation (shared dimensions + multiple fact tables)

**Dimensions**
- `DimTime` (DateSID, Year, Month, Day)  
- `DimCustomer` (CustomerSID, Gender, Age)  
- `DimVehicle` (VehicleSID, VIN, Model, Year_of_production, Body, Transmission, Color, Interior)  
- `DimSeller` (SellerSID, SellerID, SellerName)  
- `DimLocation` (LocationSID, LocationID, State, Region, ZipCode)

**Fact tables**
- `FactSales` — SalesSID, SellingPrice, DateSID, VehicleSID, CustomerSID, SellerSID, LocationSID  
- `FactValuation` — ValuationSID, Condition, MMR, SellingPrice, ValueGap, DateSID, VehicleSID, LocationSID

Surrogate keys are used for performance and referential consistency.

---

## ETL process (SSIS)

**Environment**
- Visual Studio with SSIS project (`ETL PROEKAT`)

**Components used**
- Flat File Source (CSV)  
- Derived Column (data cleaning / transformations)  
- Lookup (dimension key mapping)  
- Data Conversion (type casting)  
- Sort (duplicate removal for dimension keys)  
- OLE DB Destination (load into SQL Server DW)  
- Execute Package Task (to control load order)

**Load order**
1. Dimensions — `DimVehicle`, `DimLocation`, `DimCustomer`, `DimSeller`, `DimTime`  
2. Fact tables — `FactSales`, `FactValuation`

---

## Business insights (summary)

- **Top-selling models:** F-150, Escape, Fusion  
- **Most popular body types:** SUV, Sedan  
- **Customer demographics:** majority aged 40–49; gender distribution ~60% male / 40% female  
- **Value retention:** largest negative deviations for vehicles aged ~10–12 years with >250k miles; best retention in North Carolina & Georgia; worst in Texas & Michigan

---