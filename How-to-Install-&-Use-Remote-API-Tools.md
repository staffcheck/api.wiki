The server software includes all the necessary API tools to utilize the API, however in cases where you want to access the API from a remote computer, please follow these instructions.

## Installing Remote API Tools:

Keep in mind that you will need to have PHP installed on whichever computer you wish to run these tools from and you will need the soap and openssl extension available.

Once you have the tools extracted you can see a list of arguments for each tool by running the tool with the help flag, here is an example:
```
php ./import.php --help
```
## Example Usages:

### Importing Employees:
Before using the import tool we highly recommend going through an import within the application at least once to make it easier to map your import file columns.

To do this first login to the application then click Company -> Import in the menu along the top of the screen, this will bring up the import wizard which will step you through the import process, be sure to save the map settings on the column mapping step.
  *Warning: If you do go through the entire import wizard on your live installation this will import data into your application.

Once you have saved the column mapping with the import wizard you will be able to export it to be used with the command line.

Here is an example of exporting a saved mapping named "Default" with the import type "User":
```
php ./import.php -server https://{{YOUR DOMAIN NAME}}/api/soap/api.php -username admin -password abc123 -object User -export_map Default default_employees.map
```

You should now be able import employees using newly exported mapping file using a command similar to this:
```
php ./import.php -server https://{{YOUR DOMAIN NAME}}/api/soap/api.php -username admin -password abc123 -object User default_employees.map data_to_import.csv
```

If you want to update existing employees and import new employees in a single operation, use a command similar to this that specifies the "-f update" argument:
```
php import\import.php -server https://{{YOUR DOMAIN NAME}}/api/soap/api.php -username admin -password abc123 -object User -f update default_employees.map data_to_import.csv
```

### Importing Punches:
Importing punches can be accomplished in a similar way as importing employee records described above. Follow those instructions for exporting a mapping file, then you can import punches with a command similar to this:
```
php import.php -server https://{{YOUR DOMAIN NAME}}/api/soap/api.php -username admin -password abc123 -object Punch punches.map data_to_import.csv
```

### Exporting Reports:
We recommend that you first create a saved report from the application that is customized as needed, then you can simply export that report by name from the command line. Keep in mind saved reports are only accessible by the employee that creates them, so you must use the same username/password when exporting reports.

If the type of report you saved was a TimeSheet Summary report, with the name "MySavedReport", you would export that report using the follow example:
```
php export_report.php -server https://{{YOUR DOMAIN NAME}}/api/soap/api.php -username admin -password abc123 -report TimesheetSummaryReport -saved_report MySavedReport timesheet_summary_report.csv csv
```

If you need to filter the report based on a specific start/end date rather than using the relative time period such as "Last Pay Period", see this example:
```
php export_report.php -server https://{{YOUR DOMAIN NAME}}/api/soap/api.php -username admin -password abc123 -report TimesheetSummaryReport -saved_report MySavedReport -time_period custom_date -filter start_date=01-Jan-19,end_date=31-Jan-19 timesheet_summary_report.csv csv
```

If you wish to utilize the API directly to programmatically perform actions that are not available from the existing tools, please see our [API usage examples](https://github.com/staffcheck/api/wiki/API-usage-examples-for-PHP).