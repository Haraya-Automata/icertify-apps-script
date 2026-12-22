# iCertify Google Apps Script

Serverless Google Workspace automation endpoints powering automated Google Drive distribution and Google Sheets audit logging for **iCertify**.

**Role:** Lead Full-Stack Developer (`Haraya Automata`) | **Live Site:** [icertify.vercel.app](https://icertify.vercel.app)  
**Related Repos:** [icertify-site](https://github.com/Haraya-Automata/icertify-site) (Web Client) | [icertify-api](https://github.com/Haraya-Automata/icertify-api) (Node.js REST API)

## How It Works

```mermaid
flowchart LR
    A["icertify-api"] -->|GET| B["create-folder.js"]
    B --> C["Create Shared Google Drive Folder"]
    A -->|"POST PDF Byte Array"| D["upload-certificate.js"]
    D --> E["Save PDF Blob to Folder"]
    D --> F["Append Audit Row to Google Sheets"]
```

1. **Batch Folder Provisioning (`create-folder.js` / `doGet`):** Called once per batch to create a new `Generated Certificates` subfolder in Google Drive, grant view-by-link sharing (`ANYONE_WITH_LINK`), and return `{ status, id, url }` as JSON.
2. **Certificate Upload (`upload-certificate.js` / `doPost`):** Receives each generated PDF byte array from `icertify-api`, reconstructs it as a Drive blob (`Utilities.newBlob`), and writes the PDF into the batch folder.
3. **Automated Audit Trail:** Immediately appends `[timestamp, issuer, fileName, folderUrl]` to the connected Google Sheet via `SpreadsheetApp` so every batch issuance is automatically logged.

## Scripts Overview

| File | Trigger | Responsibility |
|---|---|---|
| `create-folder.js` | `doGet(e)` | Creates and shares a batch folder in Google Drive |
| `upload-certificate.js` | `doPost(e)` | Saves each PDF file to Drive and logs metadata to Google Sheets |

## Tech Stack

- **Platform:** Google Apps Script (JavaScript)
- **Services:** Google Drive (`DriveApp`), Google Sheets (`SpreadsheetApp`), `Utilities`, `ContentService`

## Deployment Notes

1. Create projects in [Google Apps Script](https://script.google.com/) for `create-folder.js` and `upload-certificate.js`.
2. Replace the parent Google Drive folder ID and target Google Sheet ID with your own IDs.
3. Deploy each script as a Web App and configure the resulting URLs inside `icertify-api/lib/upload-to-drive.js`.
