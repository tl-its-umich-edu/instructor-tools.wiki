## This is a Work in Progress
### NGrok Setup
Get this app started with NGROK (Docs TBD). Need to have the front and backend running currently in dev so you need to an ngrok auth token.

### Canvas Setup
* Go to your Canvas Admin for your instance -> Developer Keys and select +LTI key
* For the URL of the backend (port 5000) use the NGrok URL and get the config, you should be able to access it at an address like `https://f1079d9f08c8.ngrok.io/lti/config/`
* Select "Enter URL" from the Dropdown and paste the URL there for the config
* Fill in an App Name like "Canvas App Explorer <my name>", your email
* In the Redirect URLs use the URL of the NGrok with `/lti/launch` like `https://f1079d9f08c8.ngrok.io/lti/config/`
* You can go back in and edit the name if you'd like at any time. You can also change the URLs
* Note the ID like 85530000000000126, you'll need this a few places later
* Click the button to turn this on

### Enable this LTI tool in a site
* Go to your Site->Settings->Apps-> +Apps
* Select "By Client ID" and use the ID above then install.
* Refresh the page, then go into Navigation and enable the tool that was added.

### Configure on localhost to work with Canvas
Go to https://f1079d9f08c8.ngrok.io/admin

Click LTI 1.3 tools under PYLTI 1.3 Tool Config

Fill in these fields
* Title: <Something like Canvas Test>
* Issuer: `https://canvas.instructure.com`
* Client ID: This was the ID again from above

* Auth Login URL: `https://canvas.instructure.com/api/lti/authorize_redirect`
* Auth Token URL: `https://canvas.instructure.com/login/oauth2/token`
* Auth audience: Leave Blank
* Key set URL: `https://canvas.instructure.com/api/lti/security/jwks`
* Key set: Leave Blank
* Tool Key: Go to https://lti-ri.imsglobal.org/keygen/index and use the keys here
* Deployment IDs: You need to get these from the platform (or have deployment ID check disabled)