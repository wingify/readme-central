---
title: Tealium
deprecated: false
hidden: false
metadata:
  robots: index
---
## **Overview**

**Import Audiences from Tealium (Feature Management)** brings Tealium audience membership into Wingify so Feature Management rules can target users based on Tealium audiences.

## **Prerequisites**

- Wingify account on Pro or Enterprise with Feature Management access
- Active Tealium Customer Data Hub account (Account + Profile) with audiences in AudienceStream
- Permission in Tealium to create Connectors / Marketplace Webhook actions

## **Configuration and Setup**

## **Step 1: Create the Wingify connection**

1. Log in to Wingify.
2. Go to **Configurations → Integrations** (or **Websites and Apps → Integrations**).
3. Open the **Tealium** tile.
4. Open the **Config** tab.
5. Click **Create connection**.
6. Select **Import Audiences from Tealium (Feature Management)**.
7. Enter the connection name and any required fields shown in the form.
8. Save the connection.
9. Select the three-dot menu, click **Edit**, and copy the displayed API key for the connection. This key will be required for the Tealium webhook header.

   <Image src="https://files.readme.io/0d8008b6fe1eaa6528b11e578659667da48e7a64a11f106205a3858f7ed1ad33-image4.png" width="500px" />


<br />

## **Step 2: Add a Webhook connector from the Tealium Marketplace**

1. In Tealium, open **Connect → Marketplace** (or click **+ New Connector**).

2. Search for **Webhook**.

3. Choose the standard **Webhook** connector.

   ![](https://files.readme.io/bf71f60efeac6b6492260c54cec158968a2d5f75fb55e8849da6685b891adf21-image3.png)

4. Select **Add AudienceStream Action**, then select **New Connector**.<br />

   <Image src="https://files.readme.io/bda2fda7dee4ff87657ac15fb94c2ce8539d9a8a00b4e95549bef9106a9c7952-image7.png" width="550px" />


<br />

## **Step 3: Create the connector**

1. Create a **New Connector**.
2. Set **Status** to **On**.
3. Enter a **Name** (required), for example, `Integration FM Audience Connector`.
4. Optionally add **Notes**.
5. Click **Done** or **Done & New Action**.

   <Image src="https://files.readme.io/d7ea1ab2081ca27d3f3f613287214d767b8002f8c617167c8c9f153d9eb8d7ed-image9.png" width="600px" />


<br />

## **Step 4: Create an action (Source)**

1. From the connector, click **+ New Action**.
2. Select the data type **Visitor Data**.
3. Choose the **Audience** source (required) — the Tealium audience you want Wingify to receive.
4. Select **Trigger - Joined Audience**.
5. Click **Next**.

   <Image src="https://files.readme.io/6a713177c71794976594ff565aecbc425e22251a9b0b9aa699f6ce7bb167e47f-image5.png" width="600px" />


<br />

## **Step 5: Choose Action Type and name**

1. Enter an **Action Name** (required), for example, `Wingify FM Audience Action`.
2. Select one of:
   - **Send Customized Data via HTTP Request (Advanced)**.
3. Click **Save**.

   <Image src="https://files.readme.io/b50dcc6b0e3f1baa883b5576347588e599544213710e2343f46d757e8da06183-image6.png" width="600px" />


<br />

## **Step 6: Configure mappings**

1. Open the **Action Mappings** tab.

2. Set **HTTP Method** to **POST**.

3. Enter the destination URL: `https://integrations.wingify.com/v1/tealium`

4. Under **Headers**, add:
   - **Visitor Attribute:** the API key copied from Wingify in Step 1
   - **Vendor Parameter:** `x-api-key`

5. Set **Body Content Type** to `application/json`.

6. Under **Body Data**, map `{{Body}}` → `Body`.

   <Image src="https://files.readme.io/183f681c8629c078f65c4d5fd1df5dcc7b5e4424fcc46db5d12dada35b0c195e-image2.png" width="600px" />


7. For Advanced actions, open **Templates** and click on **Add Mapping** as shown in the image.

   <Image src="https://files.readme.io/fdf81c552968175eee7c7a9266d9faff27735c480896bf4364a329d99e1fac8e-image8.png" width="650px" />


8. To configure **Body Template Definitions**, select **Add Template Definition**, choose **Body**, and insert the JSON payload below.

   ```json
   {
     "visitor_id": "{{visitor_id}}",
     "audience_name": "{{audience_name}}",
     "audience_id": "{{audience_id}}",
     "action": "joined_audience"
   }
   ```

<Image src="https://files.readme.io/0a1b464988aeb3898b5e8eeda1ee5beb94573080183e3934cda248bea74495ea-image10.png" width="650px" />


<br />

## **Step 7: Add audiences to the connection in Wingify**

1. On the Wingify connection row, click **Add Audiences**.
2. Search and select Tealium audiences.
3. Click **Add**.

<Image src="https://files.readme.io/4cf7691e32119c1ab955bac4aa84005217b2ec9f80c2de3375ad0886fc9f54ed-image1.png" width="550px" />


<br />

## **Step 8: SDK Setup (Node.js Example)**

<br />

#### **8.1 Install and Initialize the Wingify SDK**

Install the official Wingify FE Node SDK:

```bash
npm install vwo-fme-node-sdk
```

#### **8.2 Setup Gateway Service**

The Gateway Service is required for real-time flag evaluation against synced segments.

**Reference:** [Wingify Gateway Service Doc](https://developers.wingify.com/v2/docs/gateway-service)

#### **8.3 Initialize the SDK with Gateway Service**

```javascript
const wingify = require('wingify-fme-node-sdk');
const wingifyClient = await vwo.init({
    sdkKey: 'YOUR_SDK_KEY',
    accountId: 'YOUR_ACCOUNT_ID',
    gatewayService: {
        url: 'YOUR_GATEWAY_SERVICE_URL'
    }
});
```

## **Step 9: Setting Up Pre-Segmentation in Wingify**

Configure the targeting rules for your feature flag:

1. Navigate to **Feature Experimentation → Feature Flags**.
2. Under the **Rules** tab, click **Create New Rollout Rule**.
3. Under **Audience**, choose **Custom Segment**.
4. In **Attribute**, select **Custom Variable**.
5. Enter the identifier name used (e.g., `PayPal`).
6. Choose **Operator → In List**.
7. Select the **Attribute List** corresponding to your Segment Audience.
8. Save the rule and toggle **ON**.

## **Step 10: Implementing Segment Targeting in SDK**

Pass the identifier inside `customVariables` to evaluate the user.

```javascript
let context = {
    id: 'UserID', // Unique user identifier
    customVariables: {
        // "PayPal" must match the key defined in Wingify Pre-segmentation
        "PayPal": "650412318e2-cfb07a69958"
    }
};
const featureFlag = wingifyClient.getFlag('featureKey', context);
if (featureFlag.isEnabled()) {
    console.log("Segmentation passed: User qualifies for the Segment audience.");
} else {
    console.log("Segmentation failed: User is not in the Segment list.");
}
```

## **Recommended Best Practices**

- Create the Wingify connection first; copy the API key before finishing Tealium mappings.
- Use a dedicated Webhook connector name for Feature Management (for example, `Integration FM Audience Connector`).

## **Troubleshooting**

| Symptom                          | Likely cause                                                 | What to do                                                                             |
| -------------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| Tealium action shows 100% Errors | Wrong URL, missing/incorrect `x-api-key`, or bad body schema | Fix Mappings/Templates; paste the Wingify API key again; retest; check Delivery Status |

## **FAQs**

**Q: Where do I create the Feature Management Tealium connection?**<br />A: In Wingify, go to **Integrations → Tealium → Config → Create connection**, then choose **Import Audiences from Tealium (Feature Management)**.

**Q: What do I do with the API key?**<br />A: Copy it from the Wingify connection, then add a Tealium webhook header `x-api-key` with that value.

**Q: Is this the same as Import Audiences and Badges for web campaigns?**<br />A: No. Web Testing/Personalization typically uses Tealium audiences/badges via LocalStorage. Feature Management uses this separate connection plus Tealium Webhook delivery.

## **Need more help?**

For further assistance or more information, contact Wingify Support.
