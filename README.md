Power BI Sales Data Model Optimization Project

📌 Project Overview
This project focuses on the end-to-end transformation of a highly fragmented and chaotic sales dataset into a high-performance, enterprise-grade data model within Microsoft Power BI.

The original raw dataset contained multiple disconnected tables with mixed granularities across transactions, customer profiles, product catalogs, shipping logistics, and geographic locations. By leveraging Power Query, Advanced Data Modeling (Star Schema), and DAX, I successfully engineered a clean, scalable, and intuitive relational model built for high-performance business intelligence reporting.

Tech Stack & Tools Used
- BI Tool: Microsoft Power BI Desktop
- ETL Engine: Power Query (M Language)
- Modeling Engine: VertiPaq Storage Engine
- Analytical Language: DAX (Data Analysis Expressions)

Architecture & Data Modeling Steps
1. Data Cleansing & ETL (Power Query)
- Normalization: Profiled and cleaned raw text, handled missing fields, and separated blended transactional and master tables.
- Entity Extraction: Normalized the messy dataset into distinct, logical business structures, separating facts from descriptive attributes.
- Table Generation: Merged and appended source data to construct clean base tables for downstream analytical processing.

2. Schema Design & Relationships
- Star Schema Configuration: Engineered a robust multidimensional model featuring multiple Fact tables and Dimension tables (Customers, Products, Locations, and Shipping).
- Relationship Cardinality: Implemented strict Many-to-One (*:1) relationships mapping from the transaction-heavy Fact tables (many side) to the Dimension lookup tables (one side).
- Filter Context Control: Utilized single-directional cross-filtering to optimize query performance and eliminate ambiguity.
- Active vs. Inactive Relationships: Managed complex logical pathways (e.g., matching multiple dates like Order Date vs. Ship Date to the date table) by implementing precise active and inactive relationship switches.

3. DAX & Time-Intelligence Engineering
- Centralized Date Dimension: Automated time-intelligence capabilities by generating a dynamic, continuous reference calendar using the CALENDARAUTO() function.
- Business Calculations: Authored optimized DAX Measures and calculated columns to evaluate core sales metrics, performance KPIs, and filter-context overrides.

Key Learning Outcomes & Achievements
- Advanced Data Architecture: Mastered the transition from flat/unstructured tabular data into an optimized schema design.
- Performance Optimization: Reduced model complexity and memory footprint by enforcing single-direction filters and proper relationship types.
- Real-World Problem Solving: Handled data ambiguity, conflicting IDs, and dual-date logic successfully.
