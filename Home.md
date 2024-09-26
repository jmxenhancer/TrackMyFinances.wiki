## **Overview**

Welcome to **TrackMyFinances**, an **open-source project** designed to help you seamlessly track and manage your **financial liabilities**, including **credit card payments** and **balances**. By integrating the **Plaid API**, **Google Tasks**, and **Google Secret Manager** through **Google Apps Script**, this project automates the process of monitoring payments, creating tasks, and tracking your financial obligations across multiple institutions supported by Plaid.


## **Step-by-Step Setup Instructions**

To get started with **TrackMyFinances**, follow the detailed setup instructions below:

### 1. **[Setting Up Plaid Production Access](https://github.com/eranandg/TrackMyFinances/wiki/1.-Setting-Up-Plaid-Production-Access)**

Plaid provides access to financial data across multiple institutions. In this section, you will:

- Create a **Plaid Account**.
- Set up **Production Access** for Plaid (consider the **Pay-As-You-Go** plan for personal use).
- Configure **Plaid Liabilities** to enable the tracking of **credit card payments** and **balances**.

### 2. **[Step-by-Step Guide for Plaid Token Handling](https://github.com/eranandg/TrackMyFinances/wiki/2.-Step%E2%80%90by%E2%80%90Step-Guide-for-Plaid-Token-Handling)**

This guide explains how to manage tokens with Plaid for secure access:

- Generate a **Link Token** for user authentication.
- Retrieve the **Public Token** manually using the **link.html** file.
- Exchange the **Public Token** for an **Access Token** to securely interact with financial institutions.

### 3. **[Setting Up Google Cloud Project and Enabling APIs](https://github.com/eranandg/TrackMyFinances/wiki/3.-Setting-Up-Google-Cloud-Project-and-Enabling-APIs)**

In this section, you'll create and configure a **Google Cloud Project**:

- Create a **Google Cloud Project** to manage resources.
- Enable the **Google Secret Manager API** to securely store **Plaid Access Tokens**.
- Enable the **Google Tasks API** to automate the creation of tasks based on your financial data.

### 4. **[Setting Up OAuth 2.0 and Configuring Script Properties](https://github.com/eranandg/TrackMyFinances/wiki/4.-Setting-Up-OAuth-2.0-and-Configuring-Script-Properties)**

To interact with Google APIs securely, you'll need to configure **OAuth 2.0**:

- Configure the **OAuth Consent Screen** for user authorization.
- Create **OAuth credentials** for your Google Cloud project.
- Set up **OAuth 2.0** credentials for use in your **Google Apps Script**.

### 5. **[Setting and Fetching Access Tokens in Secret Manager](https://github.com/eranandg/TrackMyFinances/wiki/5.-Setting-and-Fetching-Access-Tokens-in-Secret-Manager)**

This section covers integrating **OAuth 2.0** authorization into your Google Apps Script:

- Store your **Plaid Access Tokens** securely in **Google Secret Manager**.
- Integrate **OAuth 2.0** handling into your **Google Apps Script** for secure access to APIs.
- Set up an **authorization callback function** and manage user consent efficiently.

### 6. **[Fetching Credit Card Details & Creating Google Tasks](https://github.com/eranandg/TrackMyFinances/wiki/6.-Fetching-Credit-Card-Details-&-Creating-Google-Tasks)**

Automate the process of fetching **credit card data** and creating tasks:

- Fetch **credit card details** from Plaid using stored **access tokens** in **Google Secret Manager**.
- Parse and log important information such as **payment due dates**, **balances**, and more.
- Automatically create or update tasks in **Google Tasks** to remind you of upcoming payment due dates and statuses.