## This is a Work in Progress
### ngrok Setup

This app has to run two ngrok URL's, one for the front-end and one for the backend. To get this running you'll have to get an auth token for ngrok. You can still use the free account.

* Go to https://ngrok.com/ and Click Login
* You can just login with your Github account for easier connection
* After this is done click your authtoken. You'll need this in a few seconds
* In the code there is an example file called `ngrok.yml.sample`. Copy this file to `ngrok.yml` and fill in your auth token on the first line
* Optional: You may need to install ngrok. There are a few ways of doing this but you can also [download the binary](https://ngrok.com/download)
* Start ngrok with the command `ngrok start --config=ngrok.yml frontend backend`. It should start with 2 URLs. The one on 3000 is the "frontend" the one on 5000 is the "backend". If you leave this process running it should persist even though sleep. If you have a paid ngrok account you should get static URLs. You will need both front and backend URL's for future steps.

### Canvas App Explorer setup

* Before you can run and build Canvas App Explorer with LTI changes you'll need to copy `.env.sample` to `.env` and fill in the ngrok frontend URL with `/dist/` as the public path for example:

`PUBLIC_PATH=https://4ceee51cb5cb.ngrok.io/dist/`

* This process should improve in future versions, and won't be needed for production
* After it's started, run the migrations if you haven't recently `docker exec -it canvas_app_explorer python manage.py migrate` and it should be ready to run.


### Canvas Setup
* Go to your Canvas Admin for your instance -> Developer Keys and select +LTI key
* For the URL of the backend (port 5000) use the ngrok URL and get the config, you should be able to access it at an address like `https://f1079d9f08c8.ngrok.io/lti/config/`
* Select "Enter URL" from the Dropdown and paste the URL there for the JSON URL field
* In the "Key Name" field, fill in an App Name like "Canvas App Explorer <my name>"
* In the "Owner Email" field, enter your email
* In the "Redirect URIs", use the URL of the ngrok with `/lti/launch/` like `https://f1079d9f08c8.ngrok.io/lti/launch/`
* Click "Save"
* You can go back in and edit the name if you'd like at any time. You can also change the URLs
* You are now in the list view of "Developer Keys". Note the newly added developer key has ID like 85530000000000126, you'll need this a few places later
* Click the button to turn this on

### Enable this LTI tool in a site
* Go to your Canvas Site, choose Settings->Apps->View App Configuration-> +Apps
* Select "By Client ID" and use the ID above then click `Submit` and `Install`.
* Refresh the page, then go into Navigation and enable the tool that was added.

### Configure on localhost to work with Canvas
Login into the backend url (port 5000), for example: https://f1079d9f08c8.ngrok.io/admin

Click LTI 1.3 tools under PYLTI 1.3 Tool Config

Fill in these fields
* Title: <Something like Canvas Test>
* Issuer: `https://canvas.instructure.com` (This may not match your instance host name)
* Client ID: This was the numeric again from the above configuration 

I *believe* these settings below for URL should match the hostname that you're using, rather than be canvas.instructure.com.

* Auth Login URL: `https://canvas.instructure.com/api/lti/authorize_redirect`
* Auth Token URL: `https://canvas.instructure.com/login/oauth2/token`
* Auth audience: Leave Blank
* Key set URL: `https://canvas.instructure.com/api/lti/security/jwks`
* Key set: Leave Blank
* Tool Key: Press the + button to add a config if you don't have one or select one.
   * Go to https://lti-ri.imsglobal.org/keygen/index and use the public/private keys here. You can re-use keys.
* Deployment IDs: You need to get these from the platform (go to Canvas->Admin->Settings->Apps, click on the Settings dropdown list and select `Deployment Id`), or have deployment ID check disabled

### Troubleshooting

* Error: {"status":"bad_request","message":"Invalid redirect_uri"}
* Solution: Check that you have a trailing slash in the Redirect URI in Canvas

* Error: Server Error 500
* Solution: Make sure you've added the correct information in the app PyLTI config

* Error: iss https://canvas.instructure.com [client_id=12340000000000126] not found in settings
* Check that the Issuer and client id in the PyLTI config match the values that are failing. These are the first two settings. 