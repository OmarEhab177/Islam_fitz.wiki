# Steps to generate access token:

## Registering a client

If you have not already registered a client, go to [Zoho developer console](https://api-console.zoho.com/) and create a Self Client.

## Generate code

- Go to `https://api-console.zoho.com/client/<clientID>`
- Choose Self Client.
- In scope type `ZohoCRM.modules.ALL` and enter Duration and Description.
- Click CREATE.
- Select Portal (CRM).
- Select organization environment.
- CREATE.
- Copy generated code

## Generate Access Token:
    
- Send a POST request to `https://accounts.zoho.com/oauth/v2/token` with the following data as form-data in the request body:
    -- redirect_uri
    -- client_secret
    -- client_id
    -- grant_type: authorization_code
    -- code: code generated from previous step
- The server will respond with a JSON object containing the access token, refresh_token.

## Use refresh token:

- Use the refresh_token generated from the previous to generate a new access token
    -- Send a POST request to `https://accounts.zoho.com/oauth/v2/token?refresh_token={refresh_token}&client_id={client_id}&client_secret={client_secret}&grant_type=refresh_token`
    -- The server response is a JSON object with the new generated access token.

## Use access token in ZohoCRM API:

- Determine which endpoint you're gonna use (i.e. `https://www.zohoapis.com/crm/v2/leads`)
- Add headers with access token:
    -- `headers = {
                'Authorization': 'Zoho-oauthtoken 1000.5d8991006d901801cc5cb3f723b0c84f.d390cb48b72b70e0405dfda8b977129b',
            }`
- Send a simple request to the endpoint with headers included.
- Server's response will contain all data from the endpoint and depending on the scope will return the data.