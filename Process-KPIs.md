In this section reports on the process KPIs are available.

Currently the analysis tool for cycle time of Q-cases and in-house FRACAS are available in the Quality KPIs page and the relevant KPIs for Field validation are available in the Field Validation KPIs page

# Quality KPIs
This section gives an overview of the status of Q-cases & FRACAS in terms of cycle time and resolution status

## Index
- [Report period](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#report-period)
- [Area selector](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#area-selector)
- [Summary table](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#summary-table)
- [New Cases table](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#new-cases-table)
- [Mean cycle time graph](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#mean-cycle-time-graph)
    - [Selecting Q-cases](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#selecting-q-cases)
    - [Additional options](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#additional-q-cases)
- [Top 10 cases in *control loop 2, 1, 0* and *FRACAS* tables](https://github.com/innio-mech-dev-sim/Reliability-Management-System/wiki/Q-cases-KPI#top-10-cases-in-control-loop-2-1-0-and-fracas-tables)

## Report period

The report period for the  quality cases is set in selecting the appropriate date in the the date selector.  
![](https://github.com/innio-mech-dev-sim/Reliability-Management-System/blob/main/date_selector_q_case_report%20_period.PNG)

## Area selector

The ares selector is used to select the quality cases based on the assigned department. The default value is Engineering.  
![](https://github.com/innio-mech-dev-sim/Reliability-Management-System/blob/main/area_q_case_report%20_period.PNG)

## Summary table

The summary table reflects the status of the quality case for the area and period selected.
- **New**: new cases created in the *selected period*
- **Open**: cases in open status (OPEN) at the *end of the report period*
- **In progress**: cases in progress status (CONTAINMENT DEFINITION, ANALYSIS FINISHED, TECHNICAL RELEASE,
                      FIELD VALIDATION NPI PLANNED) at the *end of the report period*
- **Closed**: cases in closed status (CCB RELEASE, CASE EXECUTION AND COST TRACKING, FLEET PROGRAM RELEASE, CLOSED) in the *report period* and are still closed at the *end of the report period*.

- **Closed YTD**: same as for closed but the period of interest is from the 1st of January of year of the end report date and the end report date
- **One off**: One off cases
- **Avg. CT**: Average cycle time is the average time cases in progress status have been *in progress* status.

## New Cases table
A table with  the quality cases created within the report period. The IDs of the Q-cases are clickable and redirect you to the Q-tool page of the case.

## Mean cycle time graph
The mean cycle time graph shows the average cycle time of cases in progress over time. Distinct averages are shown for the 3 control loops and in field FRACAS.

The report period is highlighted in green

## Q-cases volume graph
This graph shows the volume of cases in progress  grouped by control loo and field FRACAS, and in open status (backlog volume).

The report period is highlighted in green

## Q-cases graph and table

This graph and table by default show the cycle time of individual cases in progress status by the of the report period. the graph also shows the box plot of the cycle time per control loop, the overall cycle time (solid block line) and cycle time for CL1, CL0 and FRACAS together (dash black line).
The color of the case marker indicates the status of the latter. The IDs of the Q-cases are clickable and redirect you to the Q-tool page of the case.The table is exportable to excel format by clicking on the Export button.

### Selecting Q-cases
Cases are selectable in the graph by clicking and dragging the rectangular selector around them. The table updates and shows the selected cases.

### Additional options
By clicking on the filter button on the top right corner of the graph card more options become available.
![](https://github.com/innio-mech-dev-sim/Reliability-Management-System/blob/main/plot_q_case_report%20_period.png)

It is possible to select the status of the cases to be shown in the graph:
- Open at the end of the report period
- In progress status at the end of the report period (default)
- Closed within the report period and in closed status at the end of the report period

It is possible to select to display the:
- cycle time (time spent in inprogress status)
- backlog time (time spent in open status)

It is possible to make the color of the case markers reflect the:
- status of the case
- areas (department) assigned to the case
- category (control loop) assigned to the case

Switching on the _show timelines_ and selecting cases an additional graph will appear below displaying the changes in status, category and area of the later in calendar time.

## Top 10 cases in *control loop 2, 1, 0* and *FRACAS* tables
These tables show the 10 cases per category with the highest cycle time **today**. This tables are not affected by the report period but only  by the area filter.


