# Prism Insurance Dashboard

### Dashboard Link : https://app.powerbi.com/groups/2d65f0d8-9c0c-42a6-b198-09e916ebef05/reports/0309d426-0601-4edd-8a04-75fac1d0c136/1e7ec74414938d6d504b?redirectedFromSignup=1&experience=power-bi

## Problem Statement

This dashboard helps Prism Insurance understand their policy and claims performance better. It enables the organization to analyze claim patterns, policy distributions, and customer demographics across different insurance products. Through comprehensive metrics and visualizations, the dashboard identifies key areas for operational improvement and risk management.

The analysis reveals that approximately 71.56% of policies are active while 28.44% are inactive. The total claim amount of 16.90M against a coverage amount of 600.33M indicates a claims ratio that requires monitoring. The dashboard helps identify age group trends, policy type performance, and claim status distributions to optimize underwriting and claims processing strategies.

Since rejected claims account for 4.4K cases compared to 3.4K settled and 2.3K pending, there's a clear opportunity to improve claims processing efficiency and reduce rejection rates through better documentation and validation processes.

## Technologies Used

- **Power BI Desktop & Service** - Data visualization and dashboard creation
- **SQL** - Data querying and transformation
- **Microsoft Fabric** - Data integration and analytics platform

## Steps Followed

### Data Preparation

- **Step 1**: Load insurance data into Power BI Desktop from SQL database/data source
- **Step 2**: Open Power Query Editor and enable "column distribution", "column quality" & "column profile" options under the Data preview section
- **Step 3**: Set column profiling to analyze the entire dataset instead of default 1000 rows
- **Step 4**: Validate data quality across all columns, checking for errors, null values, and inconsistencies in policy, claim, and customer data
- **Step 5**: Handle missing values appropriately - null values in numeric fields were excluded from calculations to maintain accuracy

### Dashboard Design

- **Step 6**: Select appropriate theme under the View tab for professional appearance
- **Step 7**: Add visual filters (Slicers) for key dimensions:
  - PolicyNumber
  - ClaimNumber
  - CustomerID
  
  These slicers enable users to drill down into specific policies, claims, or customer segments

### Key Metrics Cards

- **Step 8**: Create three prominent card visuals displaying:
  - **Premium Amount**: 5.97M - Total premiums collected
  - **Coverage Amount**: 600.33M - Total insurance coverage provided
  - **Claim Amount**: 16.90M - Total claims processed
  
  These KPIs provide immediate insight into the portfolio's financial performance

### Gender Distribution

- **Step 9**: Add card visuals showing customer count by gender:
  - Male Count: 5K
  - Female Count: 5K
  
  This ensures balanced demographic representation in the portfolio

### Premium Analysis by Policy Type

- **Step 10**: Create horizontal bar chart showing "PremiumAmount by PolicyType":
  - Travel: 2.5M (highest premium category)
  - Health: 1.2M
  - Auto: 1.0M
  - Life: 0.7M
  - Home: 0.6M
  
  This visualization helps identify the most profitable policy segments

### Policy Status Analysis

- **Step 11**: Design donut chart for "Active/Inactive Policies":
  - Active Policies: 7.16K (71.56%)
  - Inactive Policies: 2.84K (28.44%)
  
  This metric tracks policy retention and lapse rates

### Claims Status Distribution

- **Step 12**: Create clustered column chart showing claim status:
  - Rejected: 4.4K
  - Settled: 3.4K
  - Pending: 2.3K
  
  This visualization highlights claims processing efficiency and areas needing attention

### Age Group Analysis

- **Step 13**: Develop line chart for "Sum of ClaimAmount by Age group":
  - Adult: 8.8M (highest claim segment)
  - Elder: 6.4M
  - Young Adult: 1.7M
  
  This trend analysis reveals which age groups generate the most claims

### Detailed Claims Table

- **Step 14**: Create comprehensive matrix table showing claims breakdown by:
  - PolicyType (Auto, Health, Home, Life, Travel)
  - Status (Pending, Rejected, Settled)
  
  Total row shows:
  - Pending: 135,815,359.94
  - Rejected: 261,565,030.54
  - Settled: 202,950.70

### Calculated Columns and Measures

- **Step 15**: Create calculated column for age grouping using DAX:

```DAX
Age Group = 
IF([Age] <= 18, "Young Adult",
IF([Age] <= 60, "Adult",
"Elder"))
```

- **Step 16**: Create measure for total policy count:

```DAX
Total Policies = COUNT(Insurance[PolicyNumber])
```

- **Step 17**: Create measure for claims ratio:

```DAX
Claims Ratio = DIVIDE([Total Claim Amount], [Total Coverage Amount], 0) * 100
```

- **Step 18**: Create measure for active policy percentage:

```DAX
% Active Policies = 
DIVIDE(
    CALCULATE(COUNT(Insurance[PolicyNumber]), Insurance[Status] = "Active"),
    COUNT(Insurance[PolicyNumber]),
    0
) * 100
```

### Branding and Design

- **Step 19**: Add company branding elements:
  - Insert text box with company name "PRISM INSURANCE PVT. LTD."
  - Use consistent color scheme (dark green theme matching brand identity)
  - Ensure professional layout with proper spacing and alignment

### Publishing

- **Step 20**: Publish the completed dashboard to Power BI Service for sharing and collaboration

## Data Model

The dashboard utilizes data from the following key tables integrated through Microsoft Fabric and SQL:

- **Policies Table**: PolicyNumber, PolicyType, PremiumAmount, CoverageAmount, Status, CustomerID
- **Claims Table**: ClaimNumber, ClaimAmount, ClaimStatus, PolicyNumber, ClaimDate
- **Customers Table**: CustomerID, Age, Gender, Location
- **Transactions Table**: Premium payments, claim disbursements, policy modifications
# Snapshot of Dashboard (Power BI Service)

<img width="1920" height="1080" alt="Prism Insurance Dashboard" src="https://github.com/user-attachments/assets/7b8080a7-6110-4a3a-bbe9-f4cdb5cd2f50" />

# Key Insights

### Overall Portfolio Performance

**Total Policies**: 10,000
- **Active Policies**: 7,160 (71.56%)
- **Inactive Policies**: 2,840 (28.44%)

**Financial Summary**:
- **Total Premium Amount**: 5.97M
- **Total Coverage Amount**: 600.33M
- **Total Claim Amount**: 16.90M
- **Claims Ratio**: 2.82%

### Policy Type Distribution

Premium contribution by policy type:

1. **Travel Insurance**: 2.5M (41.87%) - Highest revenue generator
2. **Health Insurance**: 1.2M (20.10%)
3. **Auto Insurance**: 1.0M (16.75%)
4. **Life Insurance**: 0.7M (11.73%)
5. **Home Insurance**: 0.6M (10.05%)

*Travel insurance dominates the portfolio, suggesting strong market presence in this segment*

### Customer Demographics

**Gender Distribution**:
- Male customers: 5,000 (50%)
- Female customers: 5,000 (50%)

*Perfect gender balance indicates inclusive marketing and product offerings*

### Claims Analysis by Status

**Claim Processing Status**:
- **Rejected Claims**: 4,400 (44%)
- **Settled Claims**: 3,400 (34%)
- **Pending Claims**: 2,300 (23%)

*High rejection rate (44%) indicates need for improved claims documentation and validation processes*

### Claims by Age Group

**Claim Amount Distribution**:
- **Adult (18-60 years)**: 8.8M (52.07%)
- **Elder (60+ years)**: 6.4M (37.87%)
- **Young Adult (<18 years)**: 1.7M (10.06%)

*Adult age group generates majority of claims, followed by elder population requiring more healthcare and life insurance claims*

### Policy Type Detailed Performance

**Settled Claims by Policy Type**:
1. Travel: 86,182 (highest settlement volume)
2. Health: 40,017
3. Auto: 32,984
4. Life: 23,121
5. Home: 20,645

**Pending Claims by Policy Type**:
1. Travel: 57,060,548
2. Health: 27,682,791
3. Auto: 20,810,615
4. Life: 17,259,587
5. Home: 13,001,816

**Rejected Claims by Policy Type**:
1. Travel: 107,395,611 (highest rejection volume - requires investigation)
2. Health: 52,401,928
3. Auto: 40,638,536
4. Life: 33,722,751
5. Home: 27,406,202

## Recommendations

Based on the dashboard insights, the following actions are recommended:

### Claims Processing Improvement

1. **Reduce Rejection Rate**: Implement better claims documentation guidelines and automated validation to reduce the 44% rejection rate
2. **Expedite Pending Claims**: Focus on the 2,300 pending claims to improve customer satisfaction and processing efficiency
3. **Travel Claims Review**: Investigate high travel insurance rejection rate (107M rejected vs 86K settled)

### Policy Management

1. **Activate Lapsed Policies**: Develop re-engagement campaigns for the 28.44% inactive policies
2. **Diversify Portfolio**: While travel insurance is profitable, reduce concentration risk by growing health and life insurance segments
3. **Age-Based Products**: Develop specialized products for the elder demographic given their significant claim contribution (6.4M)

### Operational Excellence

1. **Claims Automation**: Implement AI-powered claims processing to improve efficiency and reduce manual errors
2. **Predictive Analytics**: Use historical claim patterns to predict and prevent fraudulent claims
3. **Customer Segmentation**: Leverage gender and age group data for personalized product offerings

## Dashboard Features

- **Interactive Filters**: Drill down by PolicyNumber, ClaimNumber, and CustomerID
- **Real-time KPIs**: Monitor premium, coverage, and claim amounts
- **Trend Analysis**: Track claims patterns across age groups
- **Status Tracking**: Monitor active/inactive policies and claim processing status
- **Comparative Analysis**: Compare performance across different policy types

## Technical Architecture

```
Data Sources (SQL Database)
         ↓
Microsoft Fabric (Data Integration)
         ↓
Power BI (Data Modeling & Transformation)
         ↓
Interactive Dashboard (Power BI Service)
```

## How to Use This Dashboard

1. **Executive Overview**: Start with the top-row KPI cards for quick financial snapshot
2. **Policy Analysis**: Use the premium by policy type chart to identify top performing segments
3. **Claims Investigation**: Review the claims status distribution and age group trends
4. **Detailed Analysis**: Use the matrix table for granular policy type and status breakdown
5. **Custom Filtering**: Apply slicers to analyze specific policies, claims, or customers

## Future Enhancements

- Add geographic distribution analysis for regional performance insights
- Implement predictive analytics for claim forecasting
- Include customer lifetime value calculations
- Add fraud detection indicators
- Integrate real-time alerts for high-value claims
- Develop mobile-optimized version for field agents

## Version History

- **v1.0** - Initial dashboard release with core metrics and visualizations
- **v1.1** - Added age group analysis and detailed claims table
- **v1.2** - Enhanced filtering capabilities and performance optimization

## Contact & Support

For questions, feedback, or technical support regarding this dashboard, please contact:
- **Dashboard Owner**: Akhaya kumar behera
- **Last Updated**: February 2026

---

**Prism Insurance Pvt. Ltd.** - Powered by Power BI, SQL, and Microsoft Fabric
