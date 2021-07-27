## This is a Work in Progress

Go to /admin

Click LTI 1.3 tools under PYLTI 1.3 Tool Config

Fill in these fields
* Title: <Something like Canvas Test>
* Issuer: `https://canvas.instructure.com`
* Client ID: You need to get this from the platform

* Auth Login URL: `https://canvas.instructure.com/api/lti/authorize_redirect`
* Auth Token URL: `https://canvas.instructure.com/login/oauth2/token`
* Auth audience: Leave Blank
* Key set URL: `https://canvas.instructure.com/api/lti/security/jwks`
* Key set: Leave Blank
* Tool Key: Go to https://lti-ri.imsglobal.org/keygen/index and use the keys here
* Deployment IDs: You need to get these from the platform (or have deployment ID check disabled)