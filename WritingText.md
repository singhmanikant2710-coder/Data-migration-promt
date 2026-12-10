Hi Geoff, John,

Agreed – no need to push the release before the freeze for this.

Option for this month's load: I already loaded the current 107 MB file into the Data Mart Trial table in our Dev database using the application's own import, so all the normal transformations are applied (85,916 rows). John, could you copy that table from Dev into the Prod staging table ([dbo].[01_DATA_01_Data Mart Trial])? That gives Geoff's team the data for the sample selection without any code deployment. After the copy, a simple row count on both sides (85,916) confirms it.

If copying from Dev is not possible, let me know and I'll share a SQL-based load script for the file instead.

Geoff – on the Review Status point: understood. I'll make Report Name and Review Status required, so a report cannot be run or exported until both are selected. Other filters will continue to apply only when selected.

Thanks,
Manikant
