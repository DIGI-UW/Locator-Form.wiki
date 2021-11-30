There are many property files that are used when configuring the project, depending on which component needs to be configured, for which environment, and for how it should affect the build.

# Properties for locator-form-webapp

this project has many property files. The main one that is picked up is under `./locator-form-webapp/src/main/resources/application.properties`. The value for `spring.profiles.active` that is set here will determine which other property file will be used (ie if `spring.profiles.active=prod` is set, then `./locator-form-webapp/src/main/resources/application-prod.properties` will be read as well).

Any changes to these files under `./locator-form-webapp/src/main/resources/` will require the project be built and redeployed.

Another file that can be used for configuring this service in production is located at `./prod/properties/locatorform-app.properties`. This file is useful for making quick changes to production environments as it doesn't require the project to be rebuilt, just restarted.

Some configuration properties are defined by other projects. We will not go into details for the configuration of these, but will make a quick summary of what they pertain to.

* google.recaptcha.secret = the recaptcha secret for verifying captcha tokens
* keycloak.security-constraints* = configuration of authentication and authorization for the api based on keycloak
* infohighway.uri = the uri of the infohighway (full path to the endpoint)
* infohighway.username = the username for querying infohighway
* infohighway.password = the password for querying the infohighway
* infohighway.connectionTimeout = connection timeout for infohighway
* infohighway.socketTimeout = socket timeout for the infohighway
* logging.level.org.itech = what level of logging should occur in the org.itech java files
* org.itech.cors.allowCredentials = allow credentials for CORS requests (default: true)
* org.itech.cors.allowedMethods = the methods for CORS requests that will be accepted (default: *)
* org.itech.cors.allowedOrigins = the origins for CORS requests that will be accepted (should correspond with the client accessible address of the frontend application)
* org.itech.locator.form.barcodelength = the length of the barcode generated (default: 36, the full ServiceRequest uuid)
* org.itech.locator.form.email.* = refer to [email configuration](https://github.com/I-TECH-UW/Locator-Form/wiki/Email-Configuration)
* org.itech.locator.form.fhir.system = the system that will be used for identifiers in the EDA namespace
* org.itech.locator.form.filler.id = The Organization id of the service expected to fulfill the request (Organization/OE-uuid)
* org.itech.locator.form.location.id = The Location that shall fulfill the request (Location/uuid)
* org.itech.locator.form.orderer.id = The Organization id of the service creating the request (Organization/EDA-uuid)
* org.itech.locator.form.questionnaire.id = The Questionnaire id that QuestionnaireResponses will point to (QuestionnaireResponse/uuid)
* org.itech.locator.form.requester.person.id = The Practitioner id of the person that will be attached to the order (Practitioner/uuid)
* org.itech.locator.form.summary.barcodeType = QR or BAR_128 (deafult: BAR_128)
* org.itech.velocity.resourcePath = where the velocity resources are read from (default: /var/lib/locatorform/velocity)
* org.openelisglobal.oe.fhir.system = the system that will be used for identifiers in the OE namespace
* server.port = the https port the api listens on
* server.http.port = the http port the api listens on (typically unused)
* spring.mail.* = refer to [email configuration](https://github.com/I-TECH-UW/Locator-Form/wiki/Email-Configuration)
* server.ssl.* = configuring ssl on the server 
* spring.profiles.active = the active profile that should be used (dev, prod, etc)





