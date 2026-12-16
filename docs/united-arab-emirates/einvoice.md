---
sidebar_position: 3
title: E-Invoice
description: A guide on E-Invoice
slug: /united-arab-emirates/e-invoice
tags: ["E-Invoice", "Submission", "Compliance"]
---

Submitting and receiving E-Invoices through SQL Account is seamlessly integrated into your existing workflow, allowing you to manage your sales and purchase transactions efficiently.

## Sales

### Sales Invoice / Cash Sales

:::info[NOTE]
Sales Invoice and Cash Sales documents generate a Peppol Invoice, which is a commercial document containing details of a transaction between you and your customer.
:::

1. Go to **Sales** > **Invoice / Cash Sales** > **New** to issue a new invoice / cash sales.

2. Select an existing customer or create a new customer.

   ![sales-invoice-customer](../../static/img/united-arab-emirates/sales-invoice-customer.png)

3. Click **More** (1) to view the mandatory information required for E-Invoice submission. The fields will be prefilled with information from the selected customer's profile. Click the 📌 (2) icon to pin the tab for easier access.

   ![sales-invoice-more](../../static/img/united-arab-emirates/sales-invoice-more.png)

4. Select the submission type for the document. By default, the submission type follows the setting in the customer's profile. You can select a different option if you wish to override the default setting for this document.

   :::info[SUBMISSION]
   - None – Exclude this document from E-Invoice submission.
   - E-Invoice – This document will be submitted as E-Invoice.

   :::

   ![sales-invoice-submission-type](../../static/img/united-arab-emirates/sales-invoice-submission-type.png)

5. Complete the invoice or cash sales entry as usual, then click **Save**.

#### E-Invoice Operations {#e-invoice-operation-sales-invoice}

After saving your Sales Invoice or Cash Sales document, you can access the available E-Invoice operations through the **Peppol** button.

Refer to the following sections for detailed instructions:

- [Submission](e-invoice-operation#submission)
- [Refresh Status](e-invoice-operation#refresh-status)
- [Log](e-invoice-operation#submission-log)

### Credit Note

:::info[NOTE]
A Peppol Credit Note is issued to correct errors, apply discounts, or account for returns relating to a previously issued E-Invoice. It reduces the value of the original invoice.

A Credit Note is generally used when the adjustment does not involve refunding money to the customer.
:::

When creating a Credit Note, you can reference a previously validated E-Invoice using either of the following methods:

:::warning[IMPORTANT]
Ensure that the referenced document is a validated E-Invoice. Documents that have not been validated cannot be retrieved as references.
:::

#### Method 1: Transfer To

1. Open the validated Sales Invoice or Cash Sales document in the entry form (Browse Mode).

2. Right-click on empty space and select **Transfer To Sales Credit Note**.

3. Click on **More** (1) to view the mandatory information required for E-Invoice submission. The fields will be prefilled with information from the referenced validated invoice. Click the 📌 (2) icon to pin the tab for easier access.

   ![sales-credit-note-more](../../static/img/united-arab-emirates/sales-credit-note-more.png)

4. Select the submission type for the document. By default, the submission type follows the setting in the customer's profile. You can select a different option if you wish to override the default setting for this document.

   :::info[SUBMISSION]
   - None – Exclude this document from Credit Note submission.
   - E-Invoice – This document will be submitted as Credit Note.

   :::

   ![sales-credit-note-submission-type](../../static/img/united-arab-emirates/sales-credit-note-submission-type.png)

5. Complete the Credit Note entry as usual, then click **Save**.

#### Method 2: Transfer From

1. Go to **Sales** > **Credit Note** > **New** to issue a new credit note.

2. Right-click on empty space and select **Transfer From Sales Invoice** / **Transfer From Cash Sale**, then do transfer from operation as usual (Choose validated documents for valid references).

3. Click on **More** (1) to view the mandatory information required for E-Invoice submission. The fields will be prefilled with information from the referenced validated invoice. Click the 📌 (2) icon to pin the tab for easier access.

   ![sales-credit-note-more](../../static/img/united-arab-emirates/sales-credit-note-more.png)

4. Select the submission type for the document. By default, the submission type follows the setting in the customer's profile. You can select a different option if you wish to override the default setting for this document.

   :::info[SUBMISSION]
   - None – Exclude this document from Credit Note submission.
   - E-Invoice – This document will be submitted as Credit Note.

   :::

   ![sales-credit-note-submission-type](../../static/img/united-arab-emirates/sales-credit-note-submission-type.png)

5. Complete the Credit Note entry as usual, then click **Save**.

#### E-Invoice Operations {#e-invoice-operation-sales-credit-note}

After saving your Credit Note, you can access the available E-Invoice operations through the Peppol button.

Refer to the following sections for detailed instructions:

- [Submission](e-invoice-operation#submission)
- [Refresh Status](e-invoice-operation#refresh-status)
- [Log](e-invoice-operation#submission-log)

## Purchase

Unlike sales documents, purchase documents are not submitted as E-Invoices by your company. Instead, you can retrieve E-Invoices received from your suppliers and import them into SQL Account.

### Purchase Invoice / Cash Purchase

When you receive an E-Invoice from your supplier, you can retrieve and import it into SQL Account to create a corresponding Purchase Invoice or Cash Purchase.

#### E-Invoice Operations {#e-invoice-operation-purchase-invoice}

You can access the available E-Invoice operations through the Peppol button after saving your Purchase Invoice or Cash Purchase document.

Refer to the following sections for detailed instructions:

- [Batch Import](e-invoice-operation#batch-import)
- [Log](e-invoice-operation#submission-log)

### Purchase Returned

A Purchase Returned document is used to record goods returned to your supplier. For E-Invoicing purposes, it corresponds to a Peppol Credit Note received from your supplier.

#### E-Invoice Operations {#e-invoice-operation-purchase-returned}

You can access the available E-Invoice operations through the Peppol button after saving your Purchase Returned document.

Refer to the following sections for detailed instructions:

- [Batch Import](e-invoice-operation#batch-import)
- [Log](e-invoice-operation#submission-log)
