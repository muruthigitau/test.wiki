## Customisations

The following are the customisations done in order for the ERPNext instance to interface with the eTims servers.

1. [Item Doctype](#item_doctype_customisations)
2. [Sales Invoice Doctype](#sales_invoice_doctype_customisations)
3. [Customer Doctype](#customer_doctype_customisations)

### Item Doctype

<a id="item_doctype_customisations"></a>

![Item Doctype Customisations](/kenya_compliance_via_slade/docs/images/item_etims_tab.png)

The **eTims Details tab** will be present for each item during and after loading of each item. The tab holds fields to various doctypes that allow one to classify each item according to the specifications provided by KRA.

**NOTE**: The information captured here is mandatory when sending sales information to the eTims servers.

The doctypes linked include:

1. **Item Classifications**: Item classifications as specified by KRA
2. **Packaging Unit**: Packaging units as specified by KRA, e.g. Jars, wooden box, etc.
3. **Unit of Quantity**: Units of Quantity as specified by KRA, e.g. kilo-gramme, grammes, etc.
4. **Product Type**: Product type as specified by KRA, e.g. finished product, raw materials, etc.
5. **Item Type**: Product type as specified by KRA, e.g. sku, consu, service, etc.
6. **Country of Origin**: The country of origin declared for the item.

The _eTims Action_ button is also present for items that have not been registered in the etims server (for the lifetime of the current instance), which are denoted by the _Item Registered?_ check field not being ticked. This is a read-only field that is updated only after successful Item registration.

### Customer Doctype

<a id="customer_doctype_customisations"></a>

![Customer Doctype Customisations](/kenya_compliance_via_slade/docs/images/customer_doctype.png)

For customers, the customisations are domiciled in the Tax tab. Also present is the eTims Actions Button where one can perform a _Customer Search_ in the eTims Servers. Successful customer searches update read-only fields in the same record and check the _Is Validated field_.

**NOTE**: Supplying the customer's KRA PIN is a pre-requisite to making the search.

### Sales Invoice

<a id="sales_invoice_doctype_customisations"></a>

![Sales Invoice Customisations](/kenya_compliance_via_slade/docs/images/sales_invoice_details.png)

Customisations on the Sales Invoice are found under the eTims Details tab. The fields in the tab are:

1. **Payment Type**: A reference to the relevant payment type for the invoice record. This is a link field, with values fetched from KRA.
2. **Transaction Progress**: A reference to the relevant transaction progress for the invoice record. This is also a link field, with values also fetched from KRA.

Fields under the _eTims Response Details_ are values received as a response from eTims. These are read-only, and only updated after a successful response is received.

![Sales Invoice Items Customisations](/kenya_compliance_via_slade/docs/images/sales_invoice_item_details.PNG)

For each item, the above fields are required in order to submit sales information to eTims. These information is fetched from the item data by default, but it can be edited on the sales invoice before submitting information.

**NOTE**: Submission of the data happens whenever one submits a sales invoice as a background job.

### Stock Movements

<a id="stock_movements"></a>

Transactions that affect stock levels are automatically submitted to the eTims Servers.

Submission of Stock Movements is achieved by sending Stock Ledger Entry records. The process has been automated through [Background Jobs](#background_jobs) to relieve users from having to manually submit Stock Balance (inventory) information, as well as changes in stocks.

**NOTE**: Only Stockable Items are submitted to eTims Servers.

### Fetching Purchases

<a id="registered_purchases"></a>

Users are able to fetch Sales details registered by other Parties that form the basis for Purchase Documents.

![Registered Purchases](/kenya_compliance_via_slade/docs/images/registered_purchases.PNG)

Once the counter-party's sales information (your purchase) is successfully fetched, you can create Items, Suppliers, Purchase Invoices, and Purchase Receits from the details.

![Registered Purchases Actions](/kenya_compliance_via_slade/docs/images/registered_purchases_actions.PNG)

**NOTE**: This feature is highly experimental and may result in discrepancies between the information fetched and the generated records, e.g. Tax Details after creating a Purchase Invoice.

### Organisation Mapping

<a id="organisation_mapping"></a>

Managing the organisation structure is achieved via mapping Companies, Branches, and Departments to the relevant Slade360 organisation structures.

#### Company Mapping

Mapping the Companies ensures correct referencing of Company Ids when submitting information.

#### Branch Mapping

![branch mapping](/kenya_compliance_via_slade/docs/images/branch.png)

#### Department Mapping

![department mapping](/kenya_compliance_via_slade/docs/images/department.png)

Mapping the Departments ensures correct referencing of Department Ids (source_organisation_unit) when submitting invoices.

#### Warehouse Mapping

<a id="warehouse_mapping"></a>

![warehouse mapping](/kenya_compliance_via_slade/docs/images/warehouse.png)

Managing Warehouses is achieved via mapping Slade360 Warehouses and Locations to the ERPNEXT Warehouse doctype on a one-to-one basis. This ensures correct referencing of Warehouse Ids when submitting stock movement information.

### Imported Item Management

<a id="imported_item_management"></a>

![imported item management](/kenya_compliance_via_slade/docs/images/fetching%20imported%20items.PNG)

The **Registered Imported Item** doctype allows one to fetch imported items declared to belong to the user's company. These Items can be of existing Items (items already in ERPNext's database) or new Items.

![imported item record view](/kenya_compliance_via_slade/docs/images/imported_item_record_view.png)

To link an Imported Item to an existing Item, you reference the Item in the _Referenced Imported Item_ field of Item doctype under the _Purchasing_ tab.

![linking item with imported item](/kenya_compliance_via_slade/docs/images/linking-imported_item.png)

Once the records have been linked, the user can submit the _converted_ (specifying the item classification of the accepted imported item) back to eTims to register the item. This is done through the _eTims Action, Submit Imported Item_ action button. This action button is active if the Item is linked to an Imported Item and the Item has not been registered prior.
