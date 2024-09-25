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