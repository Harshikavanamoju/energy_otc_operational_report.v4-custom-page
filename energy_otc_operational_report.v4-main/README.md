## Application Details
|               |
| ------------- |
|**Generation Date and Time**<br>Mon Dec 14 2026 17:15:24 GMT+0000 (Coordinated Universal Time)|
|**App Generator**<br>SAP Fiori Application Generator|
|**App Generator Version**<br>1.34.0|
|**Generation Platform**<br>SAP Business Application Studio|
|**Template Used**<br>List Report Page V4|
|**Service Type**<br>SAP System (ABAP On-Premise)|
|**Service URL**<br>http://saps4hana:44300/sap/opu/odata4/sap/zui_otcoperationalreport_o4/srvd/sap/zui_otcoperationalreport/0001/|
|**Module Name**<br>energy_otc_operational_report|
|**Application Title**<br>Energy OTC Operational Report|
|**Namespace**<br>zns.zf_otc|
|**UI5 Theme**<br>sap_horizon|
|**UI5 Version**<br>1.120.14|
|**Enable TypeScript**<br>False|
|**Add Eslint configuration**<br>True, see https://www.npmjs.com/package/@sap-ux/eslint-plugin-fiori-tools#rules for the eslint rules.|
|**Value Help Metadata**<br>Downloaded for external services|
|**Main Entity**<br>ZC_OPERATIONAL_REPORT|

## energy_otc_operational_report

An SAP Fiori application.

### Starting the generated app

-   This app has been generated using the SAP Fiori tools - App Generator, as part of the SAP Fiori tools suite.  To launch the generated application, run the following from the generated application root folder:

```
    npm start
```

- It is also possible to run the application using mock data that reflects the OData Service URL supplied during application generation.  In order to run the application with Mock Data, run the following from the generated app root folder:

```
    npm run start-mock
```

#### Pre-requisites:

1. Active NodeJS LTS (Long Term Support) version and associated supported NPM version.  (See https://nodejs.org)



## V2 → V4 port (custom page)

The report screen of the former OData V2 app (ZC_OTC_OPERATIONAL_REPORT_CDS) now runs in this app on the
OData V4 service `zui_otcoperationalreport` as a Fiori elements custom page (Flexible Programming Model).

| File | Purpose |
| --- | --- |
| `webapp/ext/view/Report.view.xml` | V2 `View1.view.xml` (filter bar, variant management, grid table, toolbar) |
| `webapp/ext/controller/Report.controller.js` | V2 `View1.controller.js`, data access rewritten for OData V4 |
| `webapp/css/style.css` | V2 styles (subtotal rows, column dialog) |

* Report data: `ZC_OPERATIONAL_REPORT` (V4 main service).
* Value helps, suggestions and the e-mail → company-code lookup: the V4 F4 services referenced by the
  `ValueListReferences` of ZC_OPERATIONAL_REPORT (resolved with `ODataMetaModel#requestValueListInfo`).
  `ZCDS_OTC_EMAIL` is reached through the value list of `ProductHierarchy`.
* "Update Plants" still uses `API_SALES_ORDER_SRV` (OData V2) because the V4 report service is read-only.
