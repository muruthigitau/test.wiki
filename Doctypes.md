## Key DocTypes

<a id="key_doctypes"></a>

The following are the key doctypes included:

1. [Current Environment Identifier](#current_env_id)
2. [Environment Settings for single and/or multiple companies](#environment_settings)
3. [Routes Reference](#routes_reference)

The app also creates a Workspace that collates important doctypes.

### Current Environment Identifier

<a id="current_env_id"></a>

This doctype is used to provide a global identifier for the current environment, which will in turn influence whether communication will happen with the Sandbox or Production eTims servers that KRA has provided.

This is a Single doctype with only two possible values: _Sandbox or Production_.

**NOTE**: The option is applied globally to all users of the current ERPNext instance.

![Current Environment Identifier](/kenya_compliance_via_slade/docs/images/current_environment_identifier.png)

### Environment Settings

<a id="environment_settings"></a>

This doctype aggregates all the settings, and credentials required for communication with the eTims Servers.

![Environment Settings](/kenya_compliance_via_slade/docs/images/environment_settings.png)

The fields present include:

1. **Branch ID**: Provided by KRA during eTIMS VSCU registration.
2. **Device Serial Number**: Issued by KRA during eTIMS VSCU registration.
3. **Company**: Links to an existing company in the ERPNext instance.
4. **Department**: Departments are required to map requests to the Slade Server and are mapped to ERPNext.
5. **Workstation**: Workstations are required to map requests to the Slade Server and are mapped to ERPNext.
6. **Server URL**: Used for all requests to eTIMS.
7. **Auth Server URL**: Used to generate the access token.
8. **Sandbox Environment Check**: Indicates whether the settings are for the Sandbox (testing) or Production (real-world) eTIMS server. Ensure the correct environment is selected.
9. **Is Active Check**: Marks the settings record as active. Only one settings record can be active for each unique combination of environment, company (and company PIN), and branch ID.

<a id="invoice_defaults"></a>

![Sales and Purchase Invoice Defaults](/kenya_compliance_via_slade/docs/images/invoice_defaults.png)

The Sales and Purchase Invoice Defaults tab allows users to set default values for sales and purchase invoices. This ensures consistency and reduces the need for manual entry.

1. **Payment Type**: The default payment type for sales invoices.
2. **Transaction Progress**: The default transaction progress for sales invoices.
3. **Purchase Type**: The default purchase type for purchase invoices.
4. **Purchase Status**: The default status for purchase invoices.
5. **Receipt Type**: The default receipt type for purchase invoices.

**NOTE**: These defaults can be overridden on individual invoices if necessary.

<a id="auth_details"></a>

![Authentication Details](/kenya_compliance_via_slade/docs/images/auth_details.png)

The Authentication Details tab includes fields for storing client secrets, keys, username, password, and token details. These fields are essential for secure communication with the eTims servers.

1. **Client Secret**: The secret key provided by Slade360.
2. **Client Key**: The client key issued by Slade360.
3. **Username**: The username for authentication.
4. **Password**: The password for authentication.
5. **Token**: The access token used for subsequent communication.

**NOTE**: If the token expires, it will be automatically regenerated upon a new eTims request.

### Routes Reference

<a id="routes_reference"></a>

![Routes Reference](/kenya_compliance_via_slade/docs/images/routes_reference.png)

This doctype holds references to the endpoints provided by KRA for the various activities. Each endpoint has an associated last request date that is updated after each eTims response. For a comprehensive documentation on the various endpoints, see the [More Details](#etims_official_documentation) section at the beginning.

**NOTE**: The _URL Path Function_ field is used as the search parameter whenever an endpoint is retrieved.
