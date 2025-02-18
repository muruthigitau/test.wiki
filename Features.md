## Key Features

The following are the key features of the application:

1. [Application Workspace](#workspace)
2. [Error Logs](#error_logs)
3. [Bulk submission of information](#bulk_submissions)
4. [Flexible setup and configuration](#flexible_setup_and_configuration)

### App Workspace

<a id="workspace"></a>

![App Workspace](/kenya_compliance_via_slade/docs/images/workspace.png)

The workspace contains shortcuts to various documents of interest concerning eTims.

**NOTE**: The workspace may look different depending on when you install the app or due to future changes.

### Error Logs

<a id="error_logs"></a>

![Example Error Log](/kenya_compliance_via_slade/docs/images/error_log.PNG)

Each request is logged in the Integration Request DocType. Any response errors are logged in the Error Log doctype. Additionally, logs are written and can also be accessed through the logs folder of the bench harbouring the running instance if the records in the Error Logs/Integration Request DocTypes are cleared.

### Bulk Submission of Information

<a id="bulk_submissions"></a>

![Bulk Submission of Records](/kenya_compliance_via_slade/docs/images/bulk_submission.PNG)

Bulk submission of information is supported for relevant DocTypes.

### Setup and Configuration

<a id="flexible_setup_and_configuration"></a>

To set up the application, follow these steps:
![Refreshing data](/kenya_compliance_via_slade/docs/images/get-codes.png)

1. **Create the eTims Settings**:

   Navigate to the eTims Settings doctype and create a new record with the necessary details.

2. **Fetch All Codes**:

   In the eTims Settings doctype, click the _Get Codes_ button to fetch the latest codes from the eTims servers.

3. **Sync the Organisation Structures**:

   In the eTims Settings doctype, click the _Sync Organisation Units_ button to synchronize the organization structure, including branches, company departments, and workstations.

4. **Submit All Mode of Payments**:

   In the eTims Settings doctype, click the _Submit Mode of Payments_ button to set up the modes of payments.

5. **Submit All Warehouses**:

   Navigate to the Warehouse list view and click the _Submit Warehouses_ button to submit all warehouse details.

6. **Classify and Register All Items**:
   Navigate to the Item list view and classify each item according to the specifications provided by KRA and submit to eTims.

By following these steps, you will ensure that your application is properly set up and ready to communicate with the eTims servers.
