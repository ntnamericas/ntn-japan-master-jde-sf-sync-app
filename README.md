# NTN Japan Master: JDE to Salesforce Sync

A MuleSoft application (`ntn-jpn-master-jde-sf-sync-app`) that copies the Japan part master from JD Edwards (Oracle) into Salesforce `Product2` records on a schedule.

## How it works

The main flow is `ntn-japan-master-jde-sapiFlow-new` in [ntn-japan-master-jde-sapi.xml](src/main/mule/ntn-japan-master-jde-sapi.xml).

1. A cron scheduler starts the flow. The default is **Wednesdays at 04:00, America/New_York** (`cron.expression` and `cron.timezone` in [common.yaml](src/main/resources/properties/common.yaml)).
2. The app counts and then selects rows from the JDE table `F57JPNPM`. The SQL is defined per environment (`db.countQuery`, `db.query`).
3. A batch job processes each row:
   - [jpn-data.dwl](src/main/resources/dwl/jpn-data.dwl) maps it to `Product2` fields.
   - The app looks for a `Product2` with `External_ID__c = <part number>-JPN-NTN`. If there is none, it looks for one by `Part_Number__c`.
   - The record is marked `Update` if a match is found, otherwise `Create`.
4. Records are aggregated in groups of 200. Creates and updates then run in parallel:
   - **Update:** Salesforce Bulk API v2 job on `Product2`, followed by an email report.
   - **Create:** Salesforce create, followed by an email report. The app then looks up the IDs of the price books with `JDE_Price_Book__c` of `11`, `3` and `4`, and sends price book entries (unit price `0`) to the Price Books API.
5. Errors are handled by [global-error-handler.xml](src/main/mule/global-error-handler.xml), which sends an alert email and propagates the error.

### Field mapping

| Salesforce field | Value |
|---|---|
| `Part_Number__c`, `ProductCode`, `Name` | `RCAA19` (trimmed) |
| `External_ID__c` | `RCAA19` + `-JPN-NTN` |
| `Stocking_Type_Code__c` | Label for the `RC74USTA` status code |
| `Update_Date__c` | `RCEVNTDATE`, if the query returns it |
| `NTN_Company_Number__c` | `00001` |
| `Origin__c` / `Source__c` | `JPN` / `JAPAN` |
| `Brand__c` / `Part_Number_Type__c` | `NTN` / `Base` |
| `IsActive` | `true` |
| Lead time, landed cost and CIF fields | Zero |

## Integrations

| System | Used for | Connector |
|---|---|---|
| JD Edwards (Oracle) | Source data | Database, `ojdbc11` |
| Salesforce | Query, create and bulk update | Salesforce and Salesforce Composite, OAuth client credentials |
| Price Books API (`ntn-pricebooks-jde-sf-sync-app`) | Price book entries for new products | HTTPS |
| Microsoft 365 | Reports and error alerts | Outlook 365, Microsoft Graph |

## Prerequisites

- Mule Runtime EE 4.9.x (`app.runtime` is 4.9.3)
- Java 17
- Maven, or Anypoint Studio
- Access to the MuleSoft repositories and Anypoint Exchange (credentials in your Maven `settings.xml`)
- Network access to the JDE database, Salesforce, the Price Books API and Microsoft Graph

## Configuration

Two runtime arguments are required:

| Argument | Description |
|---|---|
| `env` | Selects the property files: `local`, `dev`, `qa`, `uat` or `prod` |
| `encrypt.key` | Blowfish key that decrypts the secure properties. Get it from the team and do not commit it. |

Files in `src/main/resources/properties/`:

| File | Contents |
|---|---|
| `common.yaml` | Schedule and shared settings |
| `<env>-properties.yaml` | Database, Salesforce, Price Books API, email and object store settings |
| `<env>-secure-properties.yaml` | Encrypted credentials, in `![...]` form |

> **Only `prod` currently has every Salesforce property the app needs.** [global.xml](src/main/mule/global.xml) reads `sf.tokenEndpoint`, `sf.oauth.consumerKey` and `sf.oauth.consumerSecret`. Add these to the other environments before running them. `qa` is also missing `app`, `pricebooks`, `smtp` and the SQL query settings.

## Run locally

1. In Anypoint Studio, choose **File > Import > Anypoint Studio project from File System** and select this folder.
2. In **Run Configurations > Arguments**, add:
   ```
   -M-Denv=<environment> -M-Dencrypt.key=<key>
   ```
3. Run the project. The flow has no HTTP listener, so it only starts on the cron schedule. To test sooner, temporarily change `cron.expression` and do not commit that change.

Running the app writes to the Salesforce org and sends email to the addresses configured for the selected environment.

## Build

```bash
mvn clean package
```

The deployable JAR is written to `target/`. Deploy it with Runtime Manager or your usual pipeline, supplying `env` and `encrypt.key` as application properties.

## Tests

There are no active tests. The cases in [the MUnit suite](src/test/munit/ntn-japan-master-jde-sapi-test-suite.xml) are commented out.

## Logging

[log4j2.xml](src/main/resources/log4j2.xml) writes to `<mule.home>/logs/ntn-japan-master-jde-sapi.log`.

## Project layout

```
src/main/mule/          Flows, connector configuration, error handler
src/main/resources/     DataWeave scripts, properties, log4j2.xml
src/test/               MUnit suite and test logging configuration
exchange-docs/          Anypoint Exchange documentation
pom.xml                 Dependencies and build
```

## Known issues

These were found by reading the code and have not been reproduced at runtime.

- **Part number match loses the Salesforce ID.** When a product is found by `Part_Number__c`, the update takes `Id` from the empty external ID result (`vars.sfresponse`) instead of `vars.partNumber`.
- **Create report attachment.** The email reads `vars.createPayload`, but the flow sets `vars.createPB`.
