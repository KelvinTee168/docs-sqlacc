---
sidebar_position: 2
title: Mandatory Fields
description: update fields for e-invoice usage
slug: /united-arab-emirates/mandatory-fields
tags: ["E-Invoice", "Data Setup", "Configuration"]
---

Before issuing an E-Invoice, ensure that all required customer information is correctly maintained in SQL Account.

## Update Customer Info

Before issuing an E-Invoice, ensure that all required customer information is correctly maintained in SQL Account.

1. Go to **Customer** > **Maintain Customer** and click **New** to create a customer or **Edit** to update an existing customer.

2. Complete the mandatory fields in the respective tabs as shown below.

   ![maintain-customer-general](../../static/img/united-arab-emirates/maintain-customer-general.png)
   ![maintain-customer-note](../../static/img/united-arab-emirates/maintain-customer-note.png)
   ![maintain-customer-tax](../../static/img/united-arab-emirates/maintain-customer-tax.png)

3. Select the default **Submission Type** for documents issued to this customer. This setting will be applied automatically when creating a new document, but can be changed during document creation if necessary.

   :::info[SUBMISSION]
   - None – Documents created for this customer will be excluded from E-Invoice submission by default.
   - E-Invoice – Documents created for this customer will be submitted as E-Invoice by default.

   :::

   ![maintain-customer-submission-type](../../static/img/united-arab-emirates/maintain-customer-submission-type.png)

## Peppol ID Lookup

You can use the Peppol ID Lookup feature to search for and retrieve a customer's or supplier's Peppol ID.

1. Go to either of the following menus:
   - **Customer** > **Maintain Customer**
   - **Supplier** > **Maintain Supplier**

   Click **New** to create a new record or **Edit** to update an existing customer or supplier.

2. Go to the **Note** tab and click the **Magnifying Glass** button to search for the customer's or supplier's Peppol ID.

   ![maintain-customer-peppol-id-lookup](../../static/img/united-arab-emirates/maintain-customer-peppol-id-lookup.png)

3. A list of matching results will appear based on the **Company Name**. Select the correct company and click **OK**.

   ![peppol-id-lookup](../../static/img/united-arab-emirates/peppol-id-lookup.png)

4. The selected Peppol ID will be automatically populated in the customer or supplier record.
