---
sidebar_position: 4
title: E-Invoicing Operation
description: A guide for E-Invoicing Operation for United Arab Emirates SQL User
slug: /united-arab-emirates/e-invoice-operation
tags: ["SQL Account", "United Arab Emirates", "E-Invoicing", "Activation"]
---

## Submission

In the E-Invoice system, different document types are mapped to their corresponding E-Invoice document types. The table below shows how each document type in SQL Account is mapped.

Refer to the relevant sections for more information about each document type.

| SQL Account Document Type                            | E-Invoice Document Type |
| ---------------------------------------------------- | ----------------------- |
| [Sales Invoice](e-invoice#sales-invoice--cash-sales) | Invoice                 |
| [Cash Sales](e-invoice#sales-invoice--cash-sales)    | Invoice                 |
| [Credit Note](e-invoice#credit-note)                 | Credit Note             |

### Single Submission

1. Click on **Peppol** > **Submit E-Invoice**

   ![sales-invoice-submit-eiv](../../static/img/united-arab-emirates/sales-invoice-submit-eiv.png)

2. A progress dialog will appear while the E-Invoice is being submitted.

   ![sales-invoice-submitting-eiv](../../static/img/united-arab-emirates/sales-invoice-submitting-eiv.png)

3. Once the submission is completed, a confirmation dialog displaying **Done** will appear.

   :::info[NOTE]
   Ensure that all required fields are correctly filled before submission to avoid errors. If the submission is refused, you will need to correct the issues and resubmit.
   :::

   ![sales-invoice-submitted-eiv](../../static/img/united-arab-emirates/sales-invoice-submitted-eiv.png)

### Batch Submission

If you have already issued multiple invoices but have not yet submitted them to the E-Invoice system, you can use the `Batch Submission` feature to submit multiple invoices in a single operation.

1. Click on **Peppol** > **Batch Submit E-Invoice...**

   ![batch-submission-button](../../static/img/united-arab-emirates/batch-submission-button.png)

2. Select the desired date range. Untick any invoices that you do not wish to submit at this time, then click **Send** to proceed.

   ![batch-submission-filter](../../static/img/united-arab-emirates/batch-submission-filter.png)

3. Check the **Status** column to view the submission status of each E-Invoice. If any errors occur, open the corresponding invoice, correct the details, and retry the submission.

   ![batch-submission-status](../../static/img/united-arab-emirates/batch-submission-status.png)

4. Return to the browse screen and click **Refresh** to view the latest submission statuses.

   ![batch-submission-refresh](../../static/img/united-arab-emirates/batch-submission-refresh.png)

## Refresh Status

You can retrieve the latest E-Invoice status in SQL Account to check whether an invoice has been successfully submitted and processed.

1. Click on **Peppol** > **Refresh E-Invoice Status**.

   ![sales-invoice-refresh-status-button](../../static/img/united-arab-emirates/sales-invoice-refresh-status-button.png)

## Submission Log

You can view the submission history of an E-Invoice through the E-Invoice Log.

1. Click on **Peppol** > **E-Invoice Log**

   ![sales-invoice-log-button](../../static/img/united-arab-emirates/sales-invoice-log-button.png)

   ![sales-invoice-log](../../static/img/united-arab-emirates/sales-invoice-log.png)

## Import

You can retrieve received E-Invoices and import them into SQL Account using the Batch Import E-Invoice feature.

Before importing, it is important to understand how the document types received from the E-Invoice system are mapped to their corresponding document types in SQL Account.

| SQL Account Document Type | E-Invoice Document Type |
| ------------------------- | ----------------------- |
| Purchase Invoice          | Invoice                 |
| Cash Purchase             | Invoice                 |
| Purchase Returned         | Credit Note             |

1. Click on **Peppol** > **Batch import E-Invoice**

   ![purchase-invoice-batch-import-button](../../static/img/united-arab-emirates/purchase-invoice-batch-import-button.png)

   ![purchase-invoice-batch-import-form](../../static/img/united-arab-emirates/purchase-invoice-batch-import-form.png)

2. Select the desired date range and click **Apply** to retrieve the E-Invoices.

   :::info[NOTE]
   - The upper table displays the list of E-Invoices received by your company
   - The lower table displays the item details of the selected E-Invoice

   :::

   ![purchase-invoice-batch-import-form-daterange](../../static/img/united-arab-emirates/purchase-invoice-batch-import-form-daterange.png)

3. Check the **Status** column to determine whether each document has already been imported. The following table explains the available statuses and their corresponding import actions.

   | Status     | Description                           | Action                         |
   | ---------- | ------------------------------------- | ------------------------------ |
   | (Blank)    | Document has not been imported yet    | Create new document            |
   | Doc Exists | Document already exists in the system | Overwrie the existing document |

4. SQL Account will automatically map the Customer/Supplier Code based on the Peppol ID.

5. There are two available import options:
   - Import (Left Button): Import the selected E-Invoice directly into SQL Account.
   - Open Document Entry (Right Button): Open the document entry screen and populate it with the details from the selected E-Invoice. You can review or modify the details before saving.

   ![purchase-invoice-batch-import](../../static/img/united-arab-emirates/purchase-invoice-batch-import.png)

6. Once the import process is completed, the Status column will be updated to **Doc Exists** if the import is successful. Otherwise, an error message will be displayed.

   ![purchase-invoice-batch-import-success](../../static/img/united-arab-emirates/purchase-invoice-batch-import-success.png)

   ![purchase-invoice-batch-import-error](../../static/img/united-arab-emirates/purchase-invoice-batch-import-error.png)
