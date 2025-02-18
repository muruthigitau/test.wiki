# Kenya Compliance via Slade360

<a id="more_details"></a>

This application integrates **ERPNext** with **Kenya Revenue Authority's (KRA) eTIMS** through the **Virtual Sales Control Unit (VSCU)**, facilitating seamless tax compliance and data synchronization. With this integration, businesses can:

- Automatically share sales and purchase transaction details with KRA.
- Update inventory records and manage customer information efficiently.
- Register items and synchronize product data with eTIMS servers.

### Why Compliance via Slade360?

While awaiting full approval by KRA, this integration provides a robust compliance solution through **Slade360**, offering businesses an efficient pathway to meet Kenyan tax regulations.

For more details about eTims and Slade360:

<a id="etims_official_documentation"></a>

- [VSCU Documentation](https://www.kra.go.ke/images/publications/VSCU_Specification_Document_v2.0.pdf)

- [Slade360 Documentation](https://developers.slade360.com/docs/getting-started)

1. [Introduction](https://github.com/muruthigitau/test/wiki/Introduction)
2. [Architectural Overview](https://github.com/muruthigitau/test/wiki/Architecture)
3. [Setup & Configuration](https://github.com/muruthigitau/test/wiki/Setup Configuration)
4. [Key Features](https://github.com/muruthigitau/test/wiki/Features)
5. [Key DocTypes](https://github.com/muruthigitau/test/wiki/DocTypes)
6. [Customisations](https://github.com/muruthigitau/test/wiki/Customisations)

For more details about eTims and Slade360:

- [VSCU Documentation](https://www.kra.go.ke/images/publications/VSCU_Specification_Document_v2.0.pdf)
- [Slade360 Documentation](https://developers.slade360.com/docs/getting-started)

## How to Install

<a id="installation"></a>

### Manual Installation/Self Hosting

<a id="manual_installation"></a>

To install the app, [Setup, Initialise, and run a Frappe Bench instance](https://frappeframework.com/docs/user/en/installation).

Once the instance is up and running, add the application to the environment by running the command below in an active Bench terminal:

`bench get-app https://github.com/navariltd/kenya-compliance-via-slade.git`

followed by:

`bench --site <your.site.name.here> install-app kenya_compliance_via_slade`

To run tests, ensure Testing is enabled in the target site by executing:

`bench --site <your.site.name.here> set-config allow_tests true`

followed by

`bench --site <your.site.name.here> run-tests --app kenya_compliance_via_slade`

**NOTE**: Replace _<your.site.name.here>_ with the target site name.

### FrappeCloud Installation

<a id="frappecloud_installation"></a>

Installing on [FrappeCloud](https://frappecloud.com/docs/introduction) can be achieved after setting up a Bench instance, and a site. The app can then be added using the _Add App_ button in the _App_ tab of the bench and referencing this repository by using the _Install from GitHub_ option if you are not able to search for the app.
