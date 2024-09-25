
1. **Inject the Link Token** into your **link.html** to generate a **Public Token**:
   - Use Plaid Link to connect to the user's financial institution.

2. **Manual Process**:
   - The public token is valid for 30 minutes.
   - Run **link.html** and capture the **public_token**.

#### **Step 3: Exchange Public Token for Access Token**

1. **Exchange the Public Token** for an **Access Token** by calling Plaid’s `/item/public_token/exchange` API:
   
   ```javascript
   const exchangePublicToken = async (publicToken) => {
       const response = await fetch('https://sandbox.plaid.com/item/public_token/exchange', {
           method: 'POST',
           headers: { 'Content-Type': 'application/json' },
           body: JSON.stringify({
               client_id: PLAID_CLIENT_ID,
               secret: PLAID_SECRET,
               public_token: publicToken
           })
       });
       const data = await response.json();
       return data.access_token;
   };
   ```

#### **Persistent Access Token:**
- **Access tokens** are persistent and can be reused indefinitely unless revoked by the institution.
- Only re-fetch the access token if needed (e.g., due to deauthorization).