## Overview

Welcome to **TrackMyFinances**, an open-source project designed to help you seamlessly track and manage your financial liabilities, such as credit card payments and balances. By integrating the **Plaid API**, **Google Tasks**, and **Google Secret Manager** through **Google Apps Script**, this project automates the process of monitoring payments, creating tasks, and tracking your financial obligations across multiple institutions supported by Plaid.

## Step-by-Step Setup Instructions

To get started with **TrackMyFinances**, follow the detailed setup instructions below:

### 1. [Setting Up Plaid Production Access](https://github.com/your-repo/wiki)
Plaid offers access to financial data for multiple institutions. In this section, you will:
- Create a **Plaid Account**.
- Set up **Production Access** for Plaid. For personal use, consider the **Pay-As-You-Go** plan.
- Configure **Plaid Liabilities** to enable tracking of credit card payments.

### 2. [Step-by-Step Guide for Plaid Token Handling](https://github.com/your-repo/wiki)
This guide explains how to manage tokens in Plaid:
- Generate a **Link Token**.
- Retrieve **Public Token** manually using the link.html file.
- Exchange the **Public Token** for an **Access Token**.

### 3. [Setting Up Google Cloud Project and Enabling APIs](https://github.com/your-repo/wiki)
- Create a **Google Cloud Project** to manage resources.
- Enable **Google Secret Manager API** for securely storing Plaid access tokens.
- Enable **Google Tasks API** for automating task creation.
  
### 4. [Setting Up OAuth 2.0 for Google Apps Script](https://github.com/your-repo/wiki)
To interact with **Google APIs**, you'll need OAuth 2.0 authorization:
- Create OAuth credentials for your project.
- Configure the **OAuth Consent Screen** for your project.
- Set up OAuth 2.0 credentials for **Google Apps Script**.

### 5. [Add OAuth 2.0 to Your Apps Script](https://github.com/your-repo/wiki)
- Integrate OAuth 2.0 handling into your **Google Apps Script**.
- Set up an authorization callback and manage user consent.

### 6. [Setting Up Secret Manager and Script Properties](https://github.com/your-repo/wiki)
- Store your **Plaid Access Tokens** securely in **Google Secret Manager**.
- Configure **Google Apps Script Properties** to store other sensitive information.

### 7. [Writing and Deploying Google Apps Script](https://github.com/your-repo/wiki)
- Write and deploy the **Google Apps Script** to automate task creation and payment tracking.
- Schedule daily triggers to check your payment activity and update Google Tasks.
