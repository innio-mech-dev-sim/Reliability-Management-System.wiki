This page gives an overview of the status of Field Validation - Key Performance Indicators

## Index
- [Key metrics](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#key-metrics)
- [Number of distinct Engines & FVs per region](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#number-of-distinct-engines--fvs-per-region)
- [Distribution of distinct engines & FVs](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#distribution-of-distinct-engines--fvs)
- [Number of FVs/Engine-Type](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#number-of-fvs--engine---type)
- [Number of Engines & FVs/Platform-Type](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#number-of-engines--fvs--platform---type)
- [Avg. FV/Engine by FV Complexity-Type](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#avg-fv--engine-by-fv-complexity---type)
- [FV Engines/Platform](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#fv-engines--platform)
- [Avg. Deviation from Plan-PVR (Closed)](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#avg-deviation-from-plan---pvr-closed)
- [Avg. Deviation from Plan-PVR (Ongoing)](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#avg-deviation-from-plan---pvr-ongoing)
- [YTD FV Cost](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#avg-deviation-from-plan---pvr-ongoing)
- [FV Cost/Platform](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Field-Validation-KPIs#fv-cost--platform)

## Key metrics

On the top of the page, the following key metrics are shown:
- **Number of FVs:** number of distinct FVs
- **Number of FV engines:** number of distinct FV engines
- **Avg. number of engines/FV:** average number of engines per FV
- **Engines beyond planned PVR:** number of engines beyond the planned PVR
- **Average deviation:** average deviation in months of FVs beyond the planned PVR
- **Average duration:** average duration of closed (within YTD) FVs

## Number of distinct Engines & FVs per region

This bar plot displays the number of engines and FVs clustered by the region (Europe & Rest of the world).

## Distribution of distinct engines & FVs

**Filter option:** Dropdown list to choose either engines or FVs to be displayed. (default: engine)

This choropleth plot displays the distribution of engines or FVs, the color reflects the number of them present in the country.

## Number of FVs / Engine - Type

**Filter option:** Dropdown list to choose an engine type to be displayed. (default: all)

This pie chart displays the number of FVs per engine, engine types that are considered respective to the settings above.

## Number of Engines & FVs / Platform - Type

This bar plot displays the number of engines grouped by their platform types.

## Avg. FV / Engine by FV Complexity - Type

**Filter option:** Dropdown list to choose an engine type to be displayed. (default: all)

This bar plot displays the average FV per engine grouped by the FV complexity. The time period for this plot is always a rolling YTD view, the resolution of the time axis is a month. Target values are displayed in a lighter color.

## FV Engines / Platform

This bar plot displays the number of active engines at the given time as a stacked bar which is group by the engine type. The time period for this plot is always a rolling YTD view, the resolution of the time axis is a month. Target value is displayed as a dashed horizontal  line.

**Target value modification:** The target value for this plot can be modified by authorized users. For authorized users this modification option is available at the left topmost side of the page.

## Avg. Deviation from Plan - PVR (Closed)

This bar plot displays the average deviation from plan in months considering only FVs that was closed within the current rolling YTD (Month of today - 1 year). Additionally, all single FVs are visualized as points.

## Avg. Deviation from Plan - PVR (Ongoing)

This bar plot displays the average deviation from plan in months considering only open/ongoing FVs. Additionally, all single FVs are visualized as points.

## YTD FV Cost

This bar plot displays the cost of FVs grouped by the engine type. The cost data for the current year is displayed. However, if there are not any data for the current year available, then the costs for the previous year will be displayed.

## FV Cost / Platform

This bar plot displays the costs for the past eight quarters. The costs are grouped by the engine type, which are visualized as stack bars.
