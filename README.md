# Supplier Dues (Android)

Offline supplier bill tracker: opening balances, bills, days remaining, partial/full payments, CSV export, backup.

## Build the APK

### Option A: Android Studio
1. Install Android Studio, then choose Open and select this `SupplierDues` folder.
2. Wait for Gradle sync (internet needed the first time).
3. Menu: Build > Build App Bundle(s) / APK(s) > Build APK(s).
4. APK: `app/build/outputs/apk/debug/app-debug.apk`. Copy it to the phone and install.

### Option B: GitHub (nothing to install)
1. Create a GitHub repository and upload the contents of this folder, including the hidden `.github` folder.
2. Open the Actions tab and run "Build APK".
3. Download the `SupplierDues-apk` artifact, unzip it and install the APK.

These are debug builds. A newer build made on another machine may not install over the old one;
save a backup in the app before uninstalling.

## How to use
1. Suppliers tab: add each supplier with credit days and opening balance.
2. Bill Dues tab: add bills. The due date fills in from the credit days and can be changed.
3. Record payments as Full or Partial, against one bill or all pending (oldest due first).
4. Backup tab: export CSV or save/restore a backup.
