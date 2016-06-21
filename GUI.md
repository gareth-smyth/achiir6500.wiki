## Component Structure
The application is a ReactJS app using events to propagate state.

* Program
  * ProgramChart
    * ChartData sparkline - Shows the currently selected chart as a sparkline.
    * CurrentRun sparkline - Shows the currently running program as a sparkline.
  * ProgramTableComponent
    * ProgramToolbar - Holds the buttons used to makes changes to the programs and to run programs.
    * ChartData datagrid - Shows and allows editing of the chart data returned from the server in a table.