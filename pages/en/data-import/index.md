# Data Import (Screenshots, Photos, and CSV)
<!-- position: 10 -->
<!-- description: How to import assets and balances from screenshots of banking or brokerage apps, photos of passbooks or statements, or CSV files from Excel, Numbers, and other apps. -->

You can read balances from banking or brokerage app screens or photos of passbooks, and bring in the assets and balances you managed in other apps or spreadsheets all at once.

| Method | Description | Where |
| --- | --- | --- |
| Import screenshots | Reads asset names and amounts from screenshots (up to 20) of balance screens in banking, brokerage, or points apps. | Icon at the top right of the Input tab, **Settings** → **Data import** |
| Update one asset | Updates the balance of one chosen asset from a single screenshot. | Icon at the top right of the Input tab |
| Take a photo | Photographs a paper passbook or statement and reads the balance. | Icon at the top right of the Input tab |
| From a CSV file | Imports a CSV file exported from Excel, Numbers, a budgeting app, and so on. You can move past records too. | **Settings** → **Data import** |

Tap the image icon at the top right of the **Input** tab to open the **Import from images** menu. The date and contents of your last import are also shown there.

![Import from images](https://raw.githubusercontent.com/shibatype1999/assett-manual/main/images/en/import-menu.png)

Everything is read on your device. Images and file contents are never sent anywhere.

![Data import](https://raw.githubusercontent.com/shibatype1999/assett-manual/main/images/en/data-import.png)

> **Caution**
> Depending on the screen layout or image quality, text may not be read correctly. Always check asset names and amounts before saving.

> **Point**
> Before a bulk import, the app automatically makes a local backup of your current data. Right after an import, you can tap **Undo import** on the completion screen to go back to how things were before.

## Importing screenshots in bulk

### 1. Take screenshots

1. In your banking, brokerage, or points app, open a balance screen that lists asset names and amounts.
2. Press the side button and the volume up button at the same time to take a screenshot. If the screen is long, take several screenshots.

**Tips for better reading**

- Turn off hidden balances (***).
- Choose screens where the name and amount are on the same line.
- Close banners and pop-ups before taking the shot.
- If an "as of" date is shown, records use that date. On table screens that list dates, names, and amounts, each row uses its own date (and currency).

**Tips for reading well and taking screenshots** in the menu shows examples of screens that can and can't be read.

### 2. Read them

1. Tap the icon at the top right of the **Input** tab → **Import screenshots** (or **Settings** → **Data import** → **From screenshots**).
2. The first time, you are asked for permission to access your photos. Allow it.
3. Select the screenshots you took (up to 20).
4. When reading is finished, the **Review import** screen opens.

### 3. Review and save

The **Review import** screen works the same way as for CSV files (→ "Reviewing and saving the import" below). For screenshots, you can also correct what was read while looking at the screenshot (→ "Correcting what was read").

### Deleting the imported screenshots

After saving, the imported screenshots are **automatically deleted from Photos**.

- iOS asks you to confirm the deletion.
- Deleted screenshots can be recovered from **Recently Deleted** in the Photos app for 30 days.
- If you allowed access to selected photos only, for example, the screenshots may not be deleted. In that case, allow full Photos access, or delete them in the Photos app.

## Updating one asset

Updates only the balance of one asset from a single screenshot. This is handy when you want to record a particular account every month.

1. Tap the icon at the top right of the **Input** tab → **Update one asset**.
2. Choose the asset under **Which asset to update?**, then choose one screenshot.
3. The amounts that were read are shown in boxes on the image. Tap the box with the amount you want. If it's wrong, you can edit the **Amount** below directly. The previous record (amount and date) and the change are also shown.
4. Tap **Save**.

After saving, the screenshot is deleted from Photos.

## Importing by taking a photo

Photograph a paper passbook or statement to record the balance.

1. Tap the icon at the top right of the **Input** tab → **Take a photo**. The first time, you are asked for permission to use the camera.
2. Take a photo of the passbook or statement.
3. On the **Pick from photo** screen, the bottom-most balance is selected. If that's wrong, tap the box with the amount you want.
4. Choose the asset under **Which asset should it go to?**, then tap **Save**.

The photo is kept neither in the app nor in your photo library.

## Importing from a CSV file

### 1. Prepare a CSV file

Use the first row for headings. Either of the following layouts can be imported.

**A. Rows (recommended)** – One record per row. Date, asset, and amount are required; currency, subcategory, and memo can be omitted.

| Date | Asset | Amount | Currency | Sub-category | Memo |
| --- | --- | --- | --- | --- | --- |
| 2026/09/30 | Bank A | 12,500 | USD | Month-end | |
| 2026/09/30 | Broker B | 3,500 | USD | | |
| 2026/09/30 | Mortgage | -180,000 | | | |

**B. Columns** – One date per row, with a column for each asset from the second column on. This is the same shape as a typical budget trend sheet.

| Date | Bank A | Broker B | Mortgage |
| --- | --- | --- | --- |
| 2026/08/31 | 12,000 | 3,400 | -181,000 |
| 2026/09/30 | 12,500 | 3,500 | -180,000 |

**Rules**

- Date: 2026/09/30, 2026-09-30, 09/30/2026, etc.
- Amount: commas and currency symbols are fine. Debts are negative (-).
- Currency: a code such as USD or JPY. Blank means the asset's currency.
- Asset: names not in the app can be created as new assets.
- Encoding: UTF-8 or Shift_JIS.
- Files can be up to 5 MB.

Tap **Export a CSV template** on the **Data import** screen to export a template with headings. If you already have assets, **Export template (with your assets)** creates a template that includes your current asset names.

**Saving from Excel or Numbers**

- Excel: File → Save As → "CSV UTF-8"
- Numbers: File → Export To → CSV

Then send the file to your iPhone with the Files app or by email.

### 2. Assign the columns

1. Tap **Settings** → **Data import** → **From a CSV file** and choose the CSV file.
2. On the CSV screen, check the layout (**Rows** or **Columns**). It is detected automatically; switch it if it's wrong.
3. Under **Columns**, check whether each column is **Date**, **Asset**, **Amount**, **Currency**, **Sub-category**, **Memo**, or **Don't use**. Columns are assigned automatically from the headings.
4. Check the results in **Preview (first 3)** and tap **Next (review …)**.

## Reviewing and saving the import

The **Review import** screen shows, for each name that was read, where it will be saved and the amount (or number of records).

![Review import](https://raw.githubusercontent.com/shibatype1999/assett-manual/main/images/en/data-import-review.png)

1. Check where each name will be saved.
   - **Existing** – Records are added to an asset already in the app.
   - **New** – A new asset is created. Its icon, currency, and category are suggested from the name. Assets whose records are all negative (such as loans) are created as liabilities.
   - Tap a row to choose again: an existing asset, **Create new asset "…"**, or **Don't import**.
2. Rows whose amount couldn't be read are marked **Enter**. If you don't enter an amount, the row isn't saved.
3. For records whose date couldn't be read (including CSV rows without a date), the date chosen under **Date for records without one** is used. Rows with their own date are recorded on that date.
4. Under **If a record exists on the same date**, choose **Overwrite** or **Skip**.
5. Tap **Save …**.

### Correcting what was read (screenshots)

For screenshot imports, tap a row to open **Correct what was read**.

- You can correct the **Name** and **Destination asset**. Turn on the "Next time, put … into this asset" option to send it to that asset automatically next time.
- With **Pick from screenshot**, tap an amount box on the screenshot to choose the amount and name again (pinch with two fingers to zoom). You can also type the amount with the number keys.
- **View all** shows the screenshots that were read.
- Use **Add a row that wasn't read** to add a missing row.

Corrected rows are marked **Corrected**, and added rows **Added**.

### After saving

When saving is finished, the **Import complete** screen appears.

- The change from the previous record is shown for each asset. Tap **View chart** to check the trend in the chart.
- The app remembers how names were matched to assets, and matches them automatically next time.
- Tap **Import more** to import more screenshots or files.
- Tap **Undo import** to go back to how things were before the import.

In the **Import from images** menu, tap the "last import" line to see your recent imports (up to 5).

> **Caution**
> Asset names and amounts that are read may contain errors. Always check them before saving.
