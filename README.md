# UK Fuel Pricing: Rockets, Feathers and Where the Money Goes

**A pricing analysis built only in Excel and Power BI.** Every number comes from an Excel formula (LINEST, INDEX/MATCH, AVERAGEIFS, array formulas) or from DAX and Power Query in Power BI. The project uses 24 years of official UK pump prices, Brent crude and exchange rates, plus a snapshot of prices at 1,100 petrol stations.

![Power BI: where the money goes](images/powerbi_1_where_the_money_goes.png)

## The questions

1. **Where does a litre of fuel's price go?** How much is tax, how much is crude oil, and how much is left for refining, distribution and retail (the "spread")?
2. **Rockets and feathers:** do pump prices rise faster when crude goes up than they fall when it goes down?
3. **Margins:** do retailers earn more while crude is falling?
4. **Station prices:** how much do prices differ by brand, by location and at motorway or trunk-road sites?

## Key findings

| | Finding |
|---|---|
| **Tax** | In the week of 21 Dec 2026, petrol cost **148.3p** a litre. **52%** of that was duty and VAT, 29% was crude oil and **27.8p** was the spread. |
| **The spread has grown** | The petrol spread over crude rose from **10.3p (2013)** to **31.8p in 2022**, and is still about **26–28p**. The diesel spread peaked at 42.7p in 2022. |
| **Rockets and feathers, since 2020** | Within 1 week, **54%** of a crude cost *rise* reaches the petrol price, against only **24%** of a *fall*. Diesel shows it more strongly: 85% against 21%. After 4 weeks the two mostly catch up. |
| **…but not before 2020** | From 2003 to 2019 the pattern did not appear: in the first week, rises passed through 40% and falls 50%. The asymmetry is a recent change. |
| **Margins** | In weeks after crude has been **falling**, the petrol spread sits **+2.3p** above its 52-week average. After crude has been **rising**, it sits **0.8p** below. The 3.1p gap is about **£1.73 per 55-litre tank**. |
| **Brands barely differ** | Median E10 is 146.9p at Asda, Esso, Shell and Texaco, and 145.9p at BP: **within about 1p**. Prices vary more inside one brand, by about 7.7p on average. |
| **Location matters more** | Average E10 runs from **139.0p in Belfast (BT)** to **152.3p in Oxford (OX)**, a 13.3p gap across 91 postcode areas. |
| **Service areas** | Sites on motorways and trunk roads charge **+12.5p a litre** more for E10 than local sites, about **£6.88 per tank**. |

![Excel: pass-through before and after 2020](images/excel_Pass_Through.png)

## What's in the repo

```
excel/UK_Fuel_Pricing.xlsx     the full analysis: raw data, formulas, charts, dashboard
powerbi/UKFuelPricing.pbix     Power BI report (data included, opens directly)
powerbi/UKFuelPricing.pbip     the same report as a Power BI Project (TMDL + PBIR text files)
images/                        screenshots of the report and the Excel charts
```

### The Excel workbook

| Sheet | What it does |
|---|---|
| **About** | Sources, definitions and how to read the workbook |
| **Dashboard** | Headline numbers, all linked to the analysis sheets, and a chart of pump, pre-tax and crude prices since 2003 |
| **Weekly** | One row per week (1,229 weeks). Brent is matched to each week with `INDEX/MATCH`, and USD/GBP is the 7-day `AVERAGEIFS`. Crude is converted to pence per litre (`Brent £ × 100 / 158.987`). Pre-tax price = `pump / (1 + VAT) − duty`. Spread = `pre-tax − crude`. It also has weekly changes split into rises and falls, with 0–4 week lags. |
| **Breakdown** | The average price build-up per year (crude, spread, duty, VAT) |
| **Pass_Through** | **Rockets and feathers regression in Excel.** `LINEST` regresses the weekly change in pre-tax price on crude rises and falls at lags 0–4. It reports cumulative pass-through, R² and standard errors, for the full period and for 2003–2019 and 2020–2026 separately. |
| **Margins** | Classifies each week by its 4-week crude trend (rising, flat or falling) and compares the spread with its previous 52-week average |
| **Stations** | 1,100 stations from the retailers' open price feeds. Formulas derive the postcode area, brand group and site type (`SUMPRODUCT(ISNUMBER(SEARCH(...)))` over a keyword list). |
| **Station_Summary** | Medians and 10th–90th percentile ranges by brand and site type, a price distribution, and the cheapest and dearest postcode areas |
| **Pump_Raw, Brent_Raw, FX_Raw** | Raw source data, unchanged |

### The Power BI report

Power Query loads four Excel tables (`Weekly`, `PassThrough`, `ByTrend`, `Stations`) into a simple model. The report has three pages:

1. **Where the money goes:** KPI cards, the yearly price build-up and the spread trend.
2. **Rockets and feathers:** slicers for period (2003–2019, 2020–2026, full) and fuel, a cumulative pass-through chart, and the spread by crude trend.
3. **Station prices:** brand medians, the service-area premium, and a heat-mapped table of postcode areas.

Some of the DAX measures:

```dax
Latest Tax Share =
VAR d = [Latest Week]
RETURN CALCULATE(
    DIVIDE(SUM(Weekly[Petrol duty]) + SUM(Weekly[Petrol VAT]), SUM(Weekly[Petrol pump])),
    ALL(Weekly), Weekly[Date] = d)

Service Area Premium =
CALCULATE(MEDIAN(Stations[E10]), Stations[Site type] = "Service area / trunk road")
    - [Median E10 Local]

Area Avg E10 =
VAR n = CALCULATE(COUNTROWS(Stations), Stations[Site type] = "Local")
RETURN IF(n >= 5, CALCULATE(AVERAGE(Stations[E10]), Stations[Site type] = "Local"))
```

![Rockets and feathers page](images/powerbi_2_rockets_and_feathers.png)
![Station prices page](images/powerbi_3_station_prices.png)

**To refresh the Power BI Project with your own copy:** open `UKFuelPricing.pbip`, go to *Transform data → Edit parameters*, and set `WorkbookPath` to the full path of `excel/UK_Fuel_Pricing.xlsx`. The `.pbix` already contains the data and opens without any setup.

## Data sources

- **Pump prices:** DESNZ *Weekly road fuel prices*, 2003 to 21 Dec 2026 (GOV.UK, Open Government Licence)
- **Brent crude:** U.S. EIA, Europe Brent spot price FOB, weekly (public domain)
- **Exchange rate:** Bank of England, USD/GBP daily spot rate (series XUDLUSS)
- **Station prices:** open price feeds from Asda, Esso and SGN Retail, published under the UK's CMA fuel price transparency scheme (snapshot taken 23–27 Dec 2026)

## Limitations

- **The spread is not profit.** It covers refining, biofuel blending, distribution, retail costs and margins together.
- **Crude stands in for wholesale.** The true wholesale price of petrol and diesel is not public. Diesel especially depends on refining margins ("crack spreads"), which spiked in 2022 and help explain its larger pass-through.
- **Pass-through is a simple model.** It uses a linear regression on weekly changes with 5 lags, with no controls for seasonality or exchange-rate effects beyond the conversion.
- **The site-type flag is approximate.** It looks for words in the address such as "motorway", "services", "junction" or a direction of travel. It catches some A-road sites and may miss some service areas.
- **The station data is one snapshot** from three retailers' feeds. Asda's feed includes former EG Group forecourts. Feeds from Tesco, BP, Shell and others could not be downloaded, so the brand comparison covers only the brands these three operators sell.

## Tools

Excel (formulas, LINEST, tables, charts) · Power BI (Power Query, DAX, PBIP)

## Licence

MIT. See [LICENSE](LICENSE). The source data stays under its own licences.
