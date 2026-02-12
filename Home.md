# 📦 Inventory Optimization Model (Documentation)

## 📋 Table of Contents
1. [Executive Summary](#-executive-summary)
2. [Mathematical Foundations](#-mathematical-foundations)
3. [Statistical Assumptions](#-statistical-assumptions)
4. [Data Processing Pipeline](#-data-processing-pipeline)
5. [Business Logic & Rules](#-business-logic--rules)
6. [Performance Metrics & KPIs](#-performance-metrics--KPIs)
7. [Implementation Details](#-implementation-details)
8. [Limitations & Assumptions](#-limitations--assumptions)
9. [Validation & Testing](#-validation--testing)
10. [References & Further Reading](#-References--Further-Reading)
11. [Future Enhancements](#-Future-Enhancements)
12. [Support & Contact](#-Support--Contact)
13. [Appendix: Sample Calculations](#-Appendix--Sample-Calculations)

## 🎯 Executive Summary

The **Inventory Optimization Model** is a sophisticated analytical framework that implements statistical inventory management principles to optimize stock levels, reduce costs, and improve service levels. This system transforms raw transaction data into actionable inventory insights through a multi-stage analytical pipeline.

### 🏆 **Key Achievements**
- **74.9% data retention** after rigorous cleaning (785,444 of 1,048,575 rows)
- **2,930 SKUs** analyzed with sufficient historical data
- **31.5% A-items** generating 80% of total revenue
- **18.2% excess inventory** identified ($289,632.72)
- **$72,408.70** potential annual savings from optimization

## 🔢 Mathematical Foundations

### 1. **Demand Statistics Calculation**

#### **Daily Demand Aggregation**
```python
# For each SKU and date combination
Daily_Demand = ∑(Quantity) for all transactions of SKU on Date
Daily_Revenue = ∑(Quantity × UnitPrice)
Avg_UnitPrice = mean(UnitPrice)
```

#### **SKU-Level Statistics**
- **Mean Daily Demand (μ_D)** = `AvgDailyDemand`
- **Standard Deviation (σ_D)** = `DemandStd`
- **Coefficient of Variation (CV)** = `σ_D / μ_D`
- **Demand Stability Classification**:
  - **Stable**: CV < 0.5 (low variability)
  - **Moderate**: 0.5 ≤ CV < 1.0
  - **Volatile**: CV ≥ 1.0 (high variability)

#### **Sample Calculation**
For SKU 22423 (top revenue generator):
- **AvgDailyDemand**: 43.5 units/day
- **DemandStd**: Calculated from daily variations
- **CV**: Classified as "Moderate" (0.5 ≤ CV < 1.0)

### 2. **ABC Classification Algorithm**

#### **Pareto Analysis Formula**
```python
# Step 1: Sort SKUs by descending TotalRevenue
Sorted_SKUs = sort(SKUs, by='TotalRevenue', descending=True)

# Step 2: Calculate cumulative revenue percentages
Cumulative_Revenue = cumulative_sum(TotalRevenue)
Cumulative_Pct = (Cumulative_Revenue / Total_Revenue_Sum) × 100

# Step 3: Assign ABC classes based on configurable thresholds
if Cumulative_Pct ≤ A_threshold: Class = 'A'
elif Cumulative_Pct ≤ B_threshold: Class = 'B'
else: Class = 'C'
```

#### **Default Thresholds**
- **A-items**: ≤ 80% cumulative revenue (high-value items)
- **B-items**: ≤ 95% cumulative revenue (medium-value items)
- **C-items**: > 95% cumulative revenue (low-value items)

#### **Pareto Efficiency Metric**
```python
Pareto_Efficiency = (SKUs_at_80% / Total_SKUs) × 100
```
- **Ideal 80/20**: Pareto_Efficiency ≤ 20%
- **Our Result**: 31.5% (922 SKUs generate 80% revenue)

### 3. **Lead Time Assignment Logic**

#### **Base Lead Times by ABC Class**
```python
base_lead_times = {
    'A': {'min': 3, 'max': 7, 'mean': 5},    # Fast-moving, high priority
    'B': {'min': 7, 'max': 14, 'mean': 10},   # Medium priority
    'C': {'min': 14, 'max': 30, 'mean': 21}   # Slow-moving, low priority
}
```

#### **Adjustment Factors**
1. **Obsolescence Risk Adjustment**:
   - High risk: ×0.7 (shorter lead times)
   - Low risk: ×1.2 (longer lead times)

2. **Unit Price Adjustment**:
   - Price > $100: ×1.3 (longer for expensive items)
   - Price < $10: ×0.8 (shorter for cheap items)

3. **Demand Stability Adjustment**:
   - Volatile: ×0.8 (shorter for unpredictable demand)
   - Stable: ×1.2 (longer for predictable demand)

#### **Lead Time Variability**
```python
LeadTimeStd = LeadTimeDays × Base_Variability × Adjustment_Factors
```
Where:
- **Base_Variability** = 20% of lead time
- **International Supplier Adjustment** = ×1.8 (if description contains import-related terms)

### 4. **Safety Stock Calculation (Core Algorithm)**

#### **Fundamental Formula**
```
Safety_Stock = Z × √[L × σ_D² + D² × σ_L²]
```

**Where:**
- **Z** = Z-score corresponding to desired service level
- **L** = Average lead time (days)
- **σ_D** = Standard deviation of daily demand
- **D** = Average daily demand (units)
- **σ_L** = Standard deviation of lead time (days)

#### **Z-score Calculation**
```python
from scipy import stats
Z_score = stats.norm.ppf(Service_Level_Target)
```

**Service Level ↔ Z-score Mapping:**
- 90% service level → Z = 1.28
- 95% service level → Z = 1.65
- 97% service level → Z = 1.88
- 99% service level → Z = 2.33

#### **Service Level Targets by ABC Class**
```python
base_service = {
    'A': 0.97,  # High-value items need high service
    'B': 0.95,  # Moderate service
    'C': 0.90   # Lower service acceptable
}
```

#### **Adjustments for Obsolescence Risk**
- **High risk**: Reduce target by 0.05 (minimum 0.85)
- **Low risk**: Increase target by 0.02 (maximum 0.99)

### 5. **Reorder Point Calculation**

#### **Correct Formula**
```
Reorder_Point = (Avg_Daily_Demand × Lead_Time_Days) + Safety_Stock
```

**NOT** `Safety_Stock + Safety_Stock` (common error avoided in this implementation)

#### **Example Calculation**
For an A-item with:
- **AvgDailyDemand** = 100 units/day
- **LeadTimeDays** = 5 days
- **SafetyStock** = 50 units
- **Reorder Point** = (100 × 5) + 50 = 550 units

### 6. **Stock Status Determination**

#### **Three-State Classification Logic**

```python
def determine_stock_status(row):
    # 1. UNDERSTOCKED condition (highest priority)
    if Current_Stock < Reorder_Point:
        shortage = Reorder_Point - Current_Stock
        return 'Understocked', f"Short by {shortage} units"
    
    # 2. OVERSTOCKED conditions (two criteria)
    overstock_conditions = []
    
    # Criterion A: Excessive days on hand
    Days_On_Hand = Current_Stock / Avg_Daily_Demand
    Max_Days = {'A': 30, 'B': 45, 'C': 60}
    
    if Days_On_Hand > Max_Days[row['ABC_Class']]:
        overstock_conditions.append(f"Excess inventory days")
    
    # Criterion B: Above tolerance threshold
    Tolerance_Factors = {'A': 1.10, 'B': 1.20, 'C': 1.30}
    Tolerance_Threshold = Reorder_Point × Tolerance_Factors[row['ABC_Class']]
    
    if Current_Stock > Tolerance_Threshold:
        overstock_conditions.append(f"Above tolerance threshold")
    
    if overstock_conditions:
        return 'Overstocked', "; ".join(overstock_conditions)
    
    # 3. OPTIMAL (default condition)
    return 'Optimal', f"Within {row['ABC_Class']}-item guidelines"
```

#### **Business Rules by ABC Class**
| ABC Class | Max Inventory Days | Tolerance Factor | Reasoning |
|-----------|-------------------|------------------|-----------|
| **A** | 30 days | 110% of Reorder Point | High-value items need tight control |
| **B** | 45 days | 120% of Reorder Point | Balanced approach for moderate items |
| **C** | 60 days | 130% of Reorder Point | Low-value items, ordering efficiency matters |

### 7. **Obsolescence Risk Scoring System**

#### **Text Pattern Matching Algorithm**
```python
def detect_obsolescence_risk(description):
    desc_upper = str(description).upper()
    
    # Define risk patterns with confidence scores
    seasonal_terms = {'CHRISTMAS': 0.9, 'XMAS': 0.9, 'EASTER': 0.8}
    fashion_terms = {'RETRO': 0.7, 'VINTAGE': 0.6, 'TRENDY': 0.8}
    perishable_terms = {'FOOD': 0.9, 'CHOCOLATE': 0.8, 'EXPIR': 0.9}
    
    # Calculate risk scores
    seasonal_score = sum(score for term, score in seasonal_terms.items() 
                         if term in desc_upper)
    # ... similar for other categories
    
    # Determine risk level based on maximum score
    max_score = max(seasonal_score, fashion_score, perishable_score)
    
    if max_score >= 0.8: risk_level = 'High'
    elif max_score >= 0.5: risk_level = 'Medium'
    else: risk_level = 'Low'
    
    return risk_level
```

#### **Risk Level Thresholds**
- **High Risk**: Score ≥ 0.8 (immediate action required)
- **Medium Risk**: 0.5 ≤ Score < 0.8 (monitor closely)
- **Low Risk**: Score < 0.5 (stable items)

## 📊 Statistical Assumptions

### 1. **Demand Distribution Assumption**
**Assumption**: Daily demand follows a **Normal Distribution**
- **Justification**: Central Limit Theorem applies for aggregated daily sales
- **Implication**: Enables use of Z-scores for safety stock calculations
- **Validation**: CV < 1.0 for 65.2% of SKUs supports normality assumption

### 2. **Lead Time Distribution**
**Assumption**: Lead time variability follows **Normal Distribution**
- **Base Variability**: 20% of mean lead time
- **International Orders**: Additional 80% variability (×1.8 multiplier)
- **Justification**: Based on supply chain industry standards

### 3. **Independence Assumptions**
- **Demand Independence**: Daily demands are independent events
- **Lead Time Independence**: Lead times are independent of demand patterns
- **SKU Independence**: Different SKUs have independent demand patterns

### 4. **Service Level Definition**
**Assumption**: Service Level = Probability{Demand During Lead Time ≤ Available Stock}
- **Cycle Service Level** (not fill rate)
- **Calculation**: `P(Demand ≤ Reorder_Point)`
- **Interpretation**: Probability of no stockout during replenishment cycle

### 5. **Holding Cost Calculation**
**Assumption**: Annual inventory carrying cost = 25%
- **Industry Standard**: 20-30% for retail/e-commerce
- **Components**: Capital cost (8-12%) + Storage (2-5%) + Risk (6-10%)
- **Daily Rate**: 0.25 / 365 = 0.0006849 per day

### 6. **Data Quality Assumptions**
1. **Cancelled Orders**: Invoice numbers starting with 'C' are cancellations
2. **Data Completeness**: CustomerID is required for valid transactions
3. **Outlier Treatment**: 99th percentile used for outlier removal
4. **Price Validity**: UnitPrice > 0 for valid transactions

## 🔄 Data Processing Pipeline

### Phase 1: Data Loading & Cleaning
```python
# Step 1: Load raw data (1,048,575 rows)
df = pd.read_excel('Online Retail.xlsx')

# Step 2: Remove cancelled orders (19,261 rows)
mask_cancelled = df['InvoiceNo'].astype(str).str.startswith('C')

# Step 3: Remove negative quantities/prices (9,608 rows)
mask_negative = (df['Quantity'] <= 0) | (df['UnitPrice'] <= 0)

# Step 4: Remove missing CustomerID (229,834 rows)
mask_missing = df['CustomerID'].isna()

# Step 5: Remove extreme outliers (7,865 rows)
q99 = df['Quantity'].quantile(0.99)
mask_outliers = df['Quantity'] > q99

# Result: 785,444 clean rows (74.9% retention)
```

### Phase 2: Feature Engineering
```python
# Time-based features
df['TotalValue'] = df['Quantity'] * df['UnitPrice']
df['Date'] = df['InvoiceDate'].dt.date
df['YearMonth'] = df['InvoiceDate'].dt.to_period('M')
df['DayOfWeek'] = df['InvoiceDate'].dt.day_name()
df['Month'] = df['InvoiceDate'].dt.month

# Aggregation
daily_demand = df.groupby(['StockCode', 'Date']).agg({
    'Quantity': 'sum',
    'TotalValue': 'sum',
    'UnitPrice': 'mean'
})
```

### Phase 3: Statistical Analysis
1. **SKU Demand Statistics**: Mean, Std, CV, Min, Max, Median
2. **Demand Pattern Classification**: Stable/Moderate/Volatile
3. **Revenue Analysis**: Total revenue, average transaction value
4. **Temporal Analysis**: Day-of-week, monthly patterns

### Phase 4: Inventory Optimization
1. **ABC Classification**: Pareto analysis
2. **Risk Assessment**: Obsolescence detection
3. **Lead Time Assignment**: ABC-based with adjustments
4. **Safety Stock Calculation**: Statistical optimization
5. **Stock Status Determination**: Three-state classification

### Phase 5: Reporting & Visualization
1. **Excel Export**: Multi-sheet comprehensive report
2. **Power BI Ready**: Optimized CSV export
3. **Visual Dashboard**: 9-panel visualization
4. **Recommendations**: Prioritized action items

## 🏢 Business Logic & Rules

### 1. **Inventory Policy by ABC Class**

| Parameter | A-Items | B-Items | C-Items | Justification |
|-----------|---------|---------|---------|---------------|
| **Service Level** | 97% | 95% | 90% | Revenue contribution |
| **Lead Time** | 3-7 days | 7-14 days | 14-30 days | Order priority |
| **Max Inventory Days** | 30 | 45 | 60 | Carrying cost impact |
| **Tolerance** | 10% | 20% | 30% | Risk tolerance |
| **Review Frequency** | Daily | Weekly | Monthly | Management attention |

### 2. **Obsolescence Risk Response**

| Risk Level | Action Plan | Review Frequency | Disposition Strategy |
|------------|-------------|------------------|---------------------|
| **High** | Immediate review | Daily | Clearance/ Discount |
| **Medium** | Monitor closely | Weekly | Promotional bundling |
| **Low** | Standard policy | Monthly | Regular replenishment |

### 3. **Stock Status Actions**

#### **Understocked Items**
```python
if Status == 'Understocked':
    Deficit = Reorder_Point - Current_Stock
    Urgency = 'Immediate' if ABC_Class == 'A' else 'High'
    Action = f"Place order for {Deficit} units immediately"
```

#### **Overstocked Items**
```python
if Status == 'Overstocked':
    Excess = Current_Stock - (Reorder_Point × Tolerance_Factor)
    Action_Plan = {
        'A-items': 'Immediate promotional activity',
        'B-items': 'Plan for next promotion cycle',
        'C-items': 'Consider donation/write-off'
    }
```

### 4. **Seasonal Item Management**
- **Detection**: Text analysis for seasonal terms
- **Planning**: Advance ordering based on seasonality
- **Clearance**: Post-season markdown strategies
- **Forecasting**: Historical seasonality patterns

## 📈 Performance Metrics & KPIs

### 1. **Inventory Health Metrics**

#### **Stock Status Distribution**
```python
Optimal_Rate = (Optimal_SKUs / Total_SKUs) × 100
Overstock_Rate = (Overstocked_SKUs / Total_SKUs) × 100
Understock_Rate = (Understocked_SKUs / Total_SKUs) × 100
```

**Targets**:
- **Optimal Rate**: > 80% (current: 14.2% - needs improvement)
- **Overstock Rate**: < 10% (current: 52.5% - critical issue)
- **Understock Rate**: < 10% (current: 33.3% - needs attention)

#### **A-Item Performance**
```python
A_Optimal_Rate = (Optimal_A_Items / Total_A_Items) × 100
```
**Current**: 7.8% (poor - high-value items poorly managed)

### 2. **Financial Metrics**

#### **Excess Inventory Value**
```python
Excess_Value = ∑(Excess_Stock × Unit_Price)
Excess_Percentage = (Excess_Value / Total_Inventory_Value) × 100
```
**Current**: $289,632.72 (18.2% of total inventory)

#### **Potential Savings**
```python
Daily_Holding_Cost = Inventory_Value × (0.25 / 365)
Annual_Savings = Excess_Holding_Cost × 365
```
**Current Potential**: $72,408.70 annually

#### **Inventory Turnover**
```python
Annual_Turns = (365 × Avg_Daily_Demand) / Current_Stock
```
**Industry Benchmarks**:
- **Excellent**: > 12 turns/year
- **Good**: 8-12 turns/year
- **Average**: 4-8 turns/year
- **Poor**: < 4 turns/year

### 3. **Service Level Metrics**

#### **Service Level Gap**
```python
Service_Level_Gap = Target_Service_Level - Achievable_Service_Level
Average_Gap = mean(Service_Level_Gap) × 100
```
**Current**: 4.8% average gap

#### **Stockout Risk**
```python
Stockout_Risk = 1 - Achievable_Service_Level
High_Risk_SKUs = count(Stockout_Risk > 0.1)
```
**Interpretation**: Probability of stockout during lead time

## ⚙️ Implementation Details

### 1. **Memory Optimization Techniques**

```python
# 1. Downcast numeric columns
df['Quantity'] = pd.to_numeric(df['Quantity'], downcast='integer')
df['UnitPrice'] = pd.to_numeric(df['UnitPrice'], downcast='float')

# 2. Use categoricals for strings
df['Country'] = df['Country'].astype('category')
df['Description'] = df['Description'].astype('string')

# 3. Remove intermediate objects
del intermediate_df
gc.collect()
```

### 2. **Performance Optimizations**

#### **Vectorized Operations**
```python
# Instead of loops
df['TotalValue'] = df['Quantity'] * df['UnitPrice']

# Groupby optimizations
daily_demand = df.groupby(['StockCode', 'Date'], observed=True).agg({
    'Quantity': 'sum',
    'TotalValue': 'sum'
})
```

#### **Parallel Processing (Potential Enhancement)**
```python
# For large datasets
from concurrent.futures import ProcessPoolExecutor

def process_sku_batch(sku_batch):
    return sku_batch.apply(calculate_metrics, axis=1)
```

### 3. **Error Handling & Validation**

```python
def validate_calculation(row):
    """Validate safety stock calculation logic"""
    assert row['SafetyStock'] >= 0, "Safety stock cannot be negative"
    assert row['ReorderPoint'] >= row['SafetyStock'], "Reorder point < Safety stock"
    assert row['ServiceLevelTarget'] <= 1.0, "Service level > 100%"
    return True
```

### 4. **Reproducibility Features**

```python
# Seed for reproducibility
np.random.seed(42)

# Timestamp for output files
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
filename = f'outputs/results_{timestamp}.xlsx'

# Logging configuration
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
```

## ⚠️ Limitations & Assumptions

### 1. **Statistical Limitations**

#### **Demand Distribution**
- **Assumption**: Normal distribution for daily demand
- **Reality**: Retail demand often has:
  - Zero-inflated distributions (many zero-sale days)
  - Intermittent demand patterns
  - Promotional spikes

#### **Lead Time Variability**
- **Assumption**: Constant variability factor (20%)
- **Reality**: Lead time variability depends on:
  - Supplier reliability
  - Transportation modes
  - Customs clearance (international)
  - Seasonality effects

### 2. **Data Limitations**

#### **Historical Data Requirements**
- **Minimum**: 30 days of sales data per SKU
- **Impact**: 1,692 SKUs excluded (36.6% of total)
- **Solution**: Consider alternative methods for new products

#### **Missing Information**
- No supplier performance data
- No transportation lead time data
- No promotional calendar information
- No product lifecycle stage data

### 3. **Business Context Limitations**

#### **No Consideration of:**
1. **Product Substitutions**: Customer willingness to substitute
2. **Bundle Products**: Items sold as sets
3. **Seasonal Trends**: Year-over-year seasonality
4. **Promotional Impact**: Price elasticity effects
5. **Supplier Constraints**: Minimum order quantities
6. **Storage Constraints**: Warehouse capacity limits

#### **Financial Simplifications**
1. **Fixed Holding Cost**: 25% regardless of product type
2. **No Stockout Costs**: Only service level targets
3. **No Ordering Costs**: EOQ not considered
4. **No Discounts**: Price variations not modeled

### 4. **Implementation Limitations**

#### **Simulated Current Stock**
```python
# Current implementation simulates stock levels
sku_stats['CurrentStock'] = (sku_stats['ReorderPoint'] * 
                            np.random.uniform(0.5, 2.0, len(sku_stats))).round(0)

# Real implementation would need:
# 1. Integration with ERP/WMS systems
# 2. Real-time stock level updates
# 3. In-transit inventory consideration
```

#### **Performance Scaling**
- **Current**: Handles ~1M transactions
- **Limitation**: Memory-intensive operations
- **Scaling Solution**: Chunk processing, database integration

## 🔍 Validation & Testing

### 1. **Unit Test Cases**

#### **Safety Stock Validation**
```python
def test_safety_stock_calculation():
    # Test case 1: Stable demand, short lead time
    test_row = {
        'AvgDailyDemand': 100,
        'DemandStd': 10,  # CV = 0.1 (stable)
        'LeadTimeDays': 5,
        'LeadTimeStd': 1,
        'ServiceLevelTarget': 0.95  # Z = 1.65
    }
    
    expected_ss = 1.65 * sqrt(5*10² + 100²*1²)
    calculated_ss = calculate_safety_stock(test_row)
    
    assert abs(calculated_ss - expected_ss) < 0.1
```

#### **ABC Classification Validation**
```python
def test_abc_classification():
    # Create test data with known distribution
    test_data = pd.DataFrame({
        'StockCode': ['A1', 'A2', 'B1', 'B2', 'C1', 'C2'],
        'TotalRevenue': [400, 300, 150, 100, 30, 20]  # Total: 1000
    })
    
    classified = perform_abc_analysis(test_data, percentiles=(70, 90))
    
    # A-items: 70% of 1000 = 700, so A1(400) + A2(300) = 700
    assert set(classified[classified['ABC_Class']=='A']['StockCode']) == {'A1', 'A2'}
```

### 2. **Sensitivity Analysis**

#### **Service Level Sensitivity**
```python
def analyze_service_level_sensitivity():
    service_levels = [0.90, 0.95, 0.97, 0.99]
    safety_stocks = []
    
    for sl in service_levels:
        test_row['ServiceLevelTarget'] = sl
        ss = calculate_safety_stock(test_row)
        safety_stocks.append(ss)
    
    # Expected: Safety stock increases exponentially with service level
    return pd.DataFrame({'ServiceLevel': service_levels, 'SafetyStock': safety_stocks})
```

#### **Lead Time Variability Impact**
```python
def analyze_lead_time_impact():
    results = []
    for lt_variability in [0.1, 0.2, 0.3, 0.5]:  # 10% to 50%
        test_row['LeadTimeStd'] = test_row['LeadTimeDays'] * lt_variability
        ss = calculate_safety_stock(test_row)
        results.append({'Variability': lt_variability, 'SafetyStock': ss})
    
    return pd.DataFrame(results)
```

### 3. **Model Validation Metrics**

#### **Forecast Accuracy**
```python
def calculate_forecast_accuracy(actual_demand, forecast_demand):
    # Mean Absolute Percentage Error
    mape = np.mean(np.abs((actual_demand - forecast_demand) / actual_demand)) * 100
    
    # Mean Absolute Error
    mae = np.mean(np.abs(actual_demand - forecast_demand))
    
    return {'MAPE': mape, 'MAE': mae}
```

#### **Service Level Achievement**
```python
def validate_service_level(historical_data, current_stock):
    """
    Validate if achieved service level matches predictions
    """
    stockouts = historical_data[historical_data['Demand'] > current_stock]
    achieved_sl = 1 - (len(stockouts) / len(historical_data))
    
    return achieved_sl
```

## 📚 References & Further Reading

### 1. **Inventory Management Theory**
1. Silver, E. A., Pyke, D. F., & Peterson, R. (1998). *Inventory Management and Production Planning and Scheduling*
2. Nahmias, S. (2005). *Production and Operations Analysis*
3. Zipkin, P. H. (2000). *Foundations of Inventory Management*

### 2. **Statistical Methods**
1. Box, G. E. P., Jenkins, G. M., & Reinsel, G. C. (2008). *Time Series Analysis: Forecasting and Control*
2. Montgomery, D. C., Jennings, C. L., & Kulahci, M. (2015). *Introduction to Time Series Analysis and Forecasting*

### 3. **Python Implementation**
1. McKinney, W. (2017). *Python for Data Analysis*
2. VanderPlas, J. (2016). *Python Data Science Handbook*

### 4. **Industry Standards**
1. APICS (2020). *Supply Chain Inventory Management*
2. CSCMP (2019). *Essential Guide to Inventory Management*

## 🚀 Future Enhancements

### 1. **Advanced Forecasting Models**
```python
# Planned enhancements:
# 1. Exponential Smoothing
from statsmodels.tsa.holtwinters import ExponentialSmoothing

# 2. ARIMA models
from statsmodels.tsa.arima.model import ARIMA

# 3. Machine Learning models
from sklearn.ensemble import RandomForestRegressor
```

### 2. **Integration Features**
- **ERP Integration**: SAP, Oracle, Microsoft Dynamics
- **Real-time Updates**: Streaming data processing
- **API Endpoints**: REST API for system integration
- **Cloud Deployment**: AWS/Azure cloud deployment

### 3. **Advanced Analytics**
- **Machine Learning**: Demand forecasting with ML
- **Optimization Algorithms**: Linear programming for global optimization
- **Simulation Models**: Monte Carlo simulation for risk analysis
- **Scenario Planning**: What-if analysis capabilities

### 4. **Business Intelligence**
- **Interactive Dashboards**: Real-time dashboards
- **Alert Systems**: Automated alerts for critical issues
- **Mobile Access**: Mobile-friendly interfaces
- **Collaboration Features**: Team collaboration tools

## 📞 Support & Contact

### **Technical Support**
- **GitHub Issues**: [Project Issues](https://github.com/trulypriyanshu/inventory-optimization-model/issues)
- **Email**: iampriyanshubhardwaj@gmail.com

---

## 📊 Appendix: Sample Calculations

### **Complete Example: SKU 85123A**

#### **1. Basic Statistics**
- **Description**: WHITE HANGING HEART T-LIGHT HOLDER
- **AvgDailyDemand**: 114.6 units/day
- **DemandStd**: 45.8 units/day (calculated)
- **DemandCV**: 0.4 (Stable demand)
- **TotalRevenue**: $185,848.68

#### **2. Classification**
- **ABC Class**: A (top 80% revenue)
- **Obsolescence Risk**: Low (no seasonal/fashion terms)
- **Risk Confidence**: 0.2

#### **3. Lead Time Assignment**
- **Base Lead Time (A-class)**: 5 days
- **Adjustments**: Low risk (+20%), Stable demand (+20%)
- **Final Lead Time**: 5 × 1.2 × 1.2 = 7.2 ≈ 7 days
- **Lead Time Std**: 7 × 0.2 = 1.4 days

#### **4. Safety Stock Calculation**
- **Service Level Target**: 0.97 (A-class base)
- **Z-score**: stats.norm.ppf(0.97) = 1.88
- **Safety Stock**: 
  ```
  SS = 1.88 × √[7 × 45.8² + 114.6² × 1.4²]
      = 1.88 × √[7 × 2097.64 + 13133.16 × 1.96]
      = 1.88 × √[14683.48 + 25741.0]
      = 1.88 × √40424.48
      = 1.88 × 201.06
      = 378 units
  ```

#### **5. Reorder Point**
```
Reorder Point = (114.6 × 7) + 378
              = 802.2 + 378
              = 1180.2 ≈ 1180 units
```

#### **6. Stock Status**
- **Current Stock (simulated)**: 2138 units
- **Days on Hand**: 2138 / 114.6 = 18.7 days
- **Tolerance Threshold**: 1180 × 1.10 = 1298 units
- **Status**: Overstocked (2138 > 1298 units)
- **Excess Stock**: 2138 - 1298 = 840 units

#### **7. Financial Impact**
- **Unit Price**: $2.30 (average)
- **Excess Value**: 840 × $2.30 = $1,932
- **Daily Holding Cost**: $1,932 × 0.25/365 = $1.32
- **Annual Excess Cost**: $1.32 × 365 = $481.80

---

*Document Version: 1.0.0*  
*Last Updated: February 10, 2026*  
*Author: Priyanshu Bhardwaj*
