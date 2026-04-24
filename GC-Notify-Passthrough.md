Create an account on GC Notify ([https://notification.canada.ca/](https://notification.canada.ca/)), you will have to request access and this should be granted quickly.

Once logged in you will see the Dashboard.

Navigate to the API integration tab and click Api Keys

Click Create API key

For testing create either a test key or a team + safelist key.

To test the GC Notify passthrough, use the postman routes in the repo, adding your GC Notify api key to the corresponding variable. Alternatively, call the API gateway routes with your API Gateway credentials and include the header X-GC-Notify-Api-Key with your key. 

You'll need to update the .env file:
`GC_NOTIFY_BASE_URL=https://api.notification.canada.ca`
