# County-Level Premature Mortality Analysis in the United States

### Overview

This county-level observational study used R to examine associations between premature mortality and socioeconomic, health behavior, and air quality indicators in the United States. The outcome was the age-adjusted rate of years of potential life lost before age 75 (YPLL-75), measured in years lost per 100,000 people.

### Data and analysis

1. **Link the data.** The analysis linked the 2018 County Health Rankings release to EPA’s 2018 annual county Air Quality Index (AQI) summary by standardizing state and county names. Five-digit FIPS codes identify counties in the health data. The EPA summary lacked FIPS codes, so the link used state and county names.
2. **Define the analysis sample.** The analysis screened for missing model inputs to form a shared complete-case sample. It used descriptive statistics and exploratory plots to examine the county-level data.
3. **Estimate and check associations.** Multiple linear regression estimated associations conditional on the covariates in each model. Regression diagnostics examined residual behavior and collinearity. Sensitivity analysis compared alternative model specifications.

![County data workflow from the two source files through county linkage, complete-case selection, and regression](assets/diagrams/data-integration-workflow.svg)

### Selected results

Of the **3,142** county records in the 2018 County Health Rankings release, **1,002** linked to the EPA county summary and **980** had complete inputs for the main regression.

![County sample selection from 3,142 health records to 1,002 EPA matches and 980 complete regression cases](assets/figures/county-sample-selection.png)

The main multiple linear regression had an **adjusted R² of 0.645** on the historical data export. This is a measure of how well the model fit the observed YPLL-75 values in the 980-county analysis sample.

### Interpretation and limitations

The mortality measure in the 2018 health data release covers 2014–2016, while the EPA summary covers 2018. The environmental measure counts monitored days when PM2.5 determined the AQI. It is an indicator of monitoring and air quality conditions, and does not measure PM2.5 concentration or individual exposure. Incomplete monitoring coverage, missed matches, and complete-case selection can limit how well the analysis represents all U.S. counties. County-level observational associations cannot establish causation or support individual-level conclusions.

### Sources and use

- University of Wisconsin Population Health Institute, *County Health Rankings & Roadmaps*. [CHR&R](https://www.countyhealthrankings.org/) · [Historical releases and data documentation](https://www.countyhealthrankings.org/health-data/methodology-and-sources/data-documentation/national-data-documentation-2010-2023) · [Premature death measure](https://www.countyhealthrankings.org/health-data/population-health-and-well-being/length-of-life/life-span/premature-death) · [Terms of use](https://www.countyhealthrankings.org/terms-use)
- U.S. Environmental Protection Agency, *AirData*, annual county AQI summary. [Download archive](https://aqs.epa.gov/aqsweb/airdata/download_files.html) · [File documentation](https://aqs.epa.gov/aqsweb/airdata/FileFormats.html)

The R implementation is maintained separately. Obtain source data from the publishers and follow their terms of use.

---

### 项目概述

本研究使用 R 分析美国县级观察性数据，考察过早死亡与社会经济、健康行为及空气质量指标之间的关联。因变量为经年龄标准化的 75 岁前潜在寿命损失率（YPLL-75），单位为每 10 万人口损失的潜在寿命年数。

### 数据与分析

1. **整合数据。** 将 2018 年发布的 County Health Rankings 数据与美国环保署（EPA）2018 年县级空气质量指数（AQI）年度汇总数据进行匹配。健康数据以五位 FIPS 代码标识县。EPA 汇总表缺少 FIPS 代码，因此以统一格式后的州名和县名作为匹配键。
2. **确定分析样本。** 筛除模型输入有缺失值的县，形成各模型共用的完整案例样本。通过描述性统计和探索性图表检查县级数据。
3. **估计并检验关联。** 使用多元线性回归估计在给定模型协变量条件下的关联。通过回归诊断检查残差表现与共线性，并以敏感性分析比较不同模型设定。

![县级数据整合流程，包括数据来源、县级匹配、完整案例筛选和回归分析](assets/diagrams/data-integration-workflow.svg)

### 主要研究结果

在 2018 年发布的 County Health Rankings 数据中，**3,142** 条县级记录有 **1,002** 条匹配到 EPA 县级汇总，其中 **980** 条具备主回归所需的全部变量。

![县级样本筛选流程：3,142 条健康记录、1,002 条 EPA 匹配记录和 980 条完整回归观测](assets/figures/county-sample-selection.png)

使用历史数据导出表拟合的主多元线性回归模型，**调整后 R² 为 0.645**。该指标衡量模型对 980 个县分析样本中观测到的 YPLL-75 值的拟合程度。

### 统计解释与研究局限

2018 年发布的健康数据所含死亡指标对应 2014–2016 年，EPA 汇总数据涵盖 2018 年。环境指标统计在有监测数据的日期中，由 PM2.5 决定 AQI 的天数，反映监测情况和空气质量状况，不能衡量 PM2.5 浓度或个人暴露水平。监测覆盖不完整、县级记录未能匹配及完整案例筛选，可能限制样本对全美各县的代表性。县级观察性关联无法确立因果关系，也无法支持个体层面的结论。

### 数据来源与使用条款

- 威斯康星大学人口健康研究所，*County Health Rankings & Roadmaps*。[CHR&R 首页](https://www.countyhealthrankings.org/) · [历史版本与数据文档](https://www.countyhealthrankings.org/health-data/methodology-and-sources/data-documentation/national-data-documentation-2010-2023) · [过早死亡指标](https://www.countyhealthrankings.org/health-data/population-health-and-well-being/length-of-life/life-span/premature-death) · [使用条款](https://www.countyhealthrankings.org/terms-use)
- 美国环保署 *AirData* 县级 AQI 年度汇总。 [数据下载存档](https://aqs.epa.gov/aqsweb/airdata/download_files.html) · [文件说明](https://aqs.epa.gov/aqsweb/airdata/FileFormats.html)

R 分析实现单独维护。请从发布机构获取原始数据，并遵守相应的使用条款。
