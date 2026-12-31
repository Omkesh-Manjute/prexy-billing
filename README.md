# Prexy Billing

A product by [Prexy Minds Private Limited](https://prexyminds.com).

[Open the cloud beta](https://prexy-billing.web.app/) · [Terms](https://prexy-billing.web.app/#terms) · [Privacy](https://prexy-billing.web.app/#privacy)

Test GST invoices, quotes, dispatches, purchasing and inventory on a phone and laptop. Use fictional data only. No payment gateway, tax filing, government registration or official e-way bill issuance is active.

## Try it

1. Use **Try demo** for local examples. These changes remain in the browser.
2. Choose **Get started** to register with email and password. Create a company and save the profile.
3. Open the same URL on another device and choose **Log in** with the same credentials. Saved records sync when forms are closed. Concurrent edits can require a refresh.
4. For a separate staff login, register a second account and copy its team ID from Companies. The owner can add that ID in Admin. Viewers can read and export records. Editors can also change sales and inventory. Only share with trusted testers.

## Architecture

Firebase Hosting serves the responsive web client. The client loads the Firebase Web SDK and the Hosting configuration endpoint. Authentication uses Firebase email and password. Firestore access is restricted by membership rules. Each company is a versioned document with separate owner and sales fields. Transactions reject stale edits. Up to five previous saves are available to the owner in Admin. These versions are not an independent disaster recovery backup. Use Settings to export a JSON copy.

This is a small beta. Each company has a client-side storage ceiling of approximately 935 KB including embedded logos. Before production, split transactions and logos into dedicated storage, validate tax and accounting behaviour, strengthen abuse controls and review privacy, legal terms and recovery procedures.

## Deploy a separate instance

Use a clean directory containing only the four repository files. Create a Firebase project, register a web app and create a Firestore database. Use the current Firebase CLI with a signed-in project owner. Run the following from the repository root with your own project ID.

    firebase deploy --project YOUR_PROJECT_ID --only auth,firestore:rules,hosting

Never put credentials, invoices, backups or private files into this directory. The hosting root is the repository root. The cloud client requires Firebase Hosting for its runtime configuration. The icon license is embedded in index.html.
