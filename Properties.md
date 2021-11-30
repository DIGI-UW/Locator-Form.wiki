There are many property files that are used when configuring the project, depending on which component needs to be configured, for which environment, and for how it should affect the build.

# Properties for locator-form-frontend

this project is quite straightforward to configure. The only file that configures the react application is `./locator-form-frontend/.env`. Changes to this file will require the project be rebuilt and redeployed.

| property | description | required | default | values |
| --- | --- | --- | --- | --- |
| REACT_APP_DATA_IMPORT_API | the url of the locator-form-webapp that this will talk to | true | | https://url:port |
| REACT_APP_RECAPTCHA_SITE_KEY | the public site key for recaptcha services | true | | |

# Properties for locator-form-webapp

this project has many property files. The main one that is picked up is under `./locator-form-webapp/src/main/resources/application.properties`. The value for `spring.profiles.active` that is set here will determine which other property file will be used (ie if `spring.profiles.active=prod` is set, then `./locator-form-webapp/src/main/resources/application-prod.properties` will be read as well).

Any changes to these files under `./locator-form-webapp/src/main/resources/` will require the project be built and redeployed.

Another file that can be used for configuring this service in production is located at `./prod/properties/locatorform-app.properties`. This file is useful for making quick changes to production environments as it doesn't require the project to be rebuilt, just restarted.

Some configuration properties are defined by other projects. We will not go into details for the configuration of these, but will make a quick summary of what they pertain to.

| property | description | required | default | values |
| --- | --- | --- | --- | --- |
| google.recaptcha.secret | the recaptcha secret for verifying captcha tokens | true | | |
| keycloak.security-constraints* | configuration of authentication and authorization for the api based on keycloak | true | | |
| infohighway.uri | the uri of the infohighway (full path to the endpoint) | true | | https://url:port/path/ |
| infohighway.username | the username for querying infohighway | true | | |
| infohighway.password | the password for querying the infohighway | true | | |
| infohighway.connectionTimeout | connection timeout for infohighway | false | | int |
| infohighway.socketTimeout | socket timeout for the infohighway | false | | int |
| logging.level.org.itech | what level of logging should occur in the org.itech java files | false | DEBUG | TRACE, DEBUG, INFO, WARN, ERROR, FATAL, OFF |
| org.itech.cors.allowCredentials | allow credentials for CORS requests | false | true | bool |
| org.itech.cors.allowedMethods | the methods for CORS requests that will be accepted | false | * | *, GET, PUT, POST, DELETE, TRACE
| org.itech.cors.allowedOrigins | the origins for CORS requests that will be accepted (should correspond with the client accessible address of the frontend application) | true | | *, https://url/ |
| org.itech.locator.form.barcodelength | the length of the barcode generated | false | 36, the full ServiceRequest uuid | int |
| org.itech.locator.form.email.* | refer to [email configuration](https://github.com/I-TECH-UW/Locator-Form/wiki/Email-Configuration) | | | |
| org.itech.locator.form.fhirstore.uri | the url of the fhirstore this will store resources in | true | | https://url:port/path/ |
| org.itech.locator.form.fhir.system | the system that will be used for identifiers in the EDA namespace | false | https://host.openelis.org/locator-form | |
| org.itech.locator.form.fhir.system.test-kit | the system that will be used for identifying the test kit id | false | https://host.openelis.org/locator-form/test-kit | |
| org.itech.locator.form.filler.id | The Organization id of the service expected to fulfill the request | true | | Organization/uuid |
| org.itech.locator.form.loinccodes | The loinc code of the test{s} that will be ordered | true | | |
| org.itech.locator.form.location.id | The Location that shall fulfill the request | true | | Location/uuid |
| org.itech.locator.form.orderer.id | The Organization id of the service creating the request | true | | Organization/uuid |
| org.itech.locator.form.questionnaire.id | The Questionnaire id that QuestionnaireResponses will point to |  true | | QuestionnaireResponse/uuid |
| org.itech.locator.form.requester.person.id | The Practitioner id of the person that will be attached to the order | true | | Practitioner/uuid |
| org.itech.locator.form.summary.barcodeType | the type of barcode on the summary pdf | false | BAR_128 |QR, BAR_128 |
| org.itech.velocity.resourcePath | where the velocity resources are read from | false |  /var/lib/locatorform/velocity | /file/path/within/docker-container |
| org.openelisglobal.oe.fhir.system | the system that will be used for identifiers in the OE namespace | | | |
| org.openhim.basicauth.* | For configuring connections through openhim | false | | |
| server.port | the https port the api listens on | | | int |
| server.http.port | the http port the api listens on (typically unused) | | | int |
| spring.mail.* | refer to [email configuration](https://github.com/I-TECH-UW/Locator-Form/wiki/Email-Configuration) | | | |
| server.ssl.* | configuring ssl on the server | true | | |
| spring.profiles.active | the active profile that should be used | false | prod | dev, prod |

# Properties for keycloak
Keycloak is primarily configured via the GUI. Files that are used for setup configuration are located in `./prod/keycloak/` and include: admin account creation instructions, db connection information, and primary realm import.

# Properties for hapi-fhir-jpaserver
Hapi-fhir-jpaserver is configured extensively with the file `./prod/properties/applicattion.yaml`. Instructions for this configuration are best found in the jpa server documentation. This server must also be configured via tomcat which is located in `./prod/tomcat/hapi_server.xml`.

# Properties for nginx
NGINX is configured via the files under `./prod/nginx/`. Consult NGINX docs for full configuration options.

# Properties for postgres
Postgres is configured using the files under `./prod/database/`. This configuration takes place once upon container creation and subsequent changes will be ignored.



