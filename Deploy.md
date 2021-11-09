# Setting up

## Installs 

### Keytool
1. `sudo apt install default-jdk`

### Docker
1. Install Docker https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04
1. Install Docker-compose https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

## reCaptcha

1. go to https://www.google.com/recaptcha/admin/create
1. Label: EDA
1. Type: reCAPTCHA v2
1. Domains: list all domains this should work for (will include subdomains)
1. Owner: the google account that owns this 
1. submit and keep page open, we will need the keys that are generated

## SSL 

### Frontend Key/Cert 

These keys/certs are used when users connect to the system. They must be properly signed by a valid CA so they are trusted by browsers. 
They will be used as a server cert for the react application, the spring boot application, and the keycloak application.
1. Generate your cert and key as `./prod/ssl/lf_frontend.crt` and `./prod/ssl/lf_frontend.key`
1. Import your certs and keys into `./prod/ssl/lf_frontend.keystore` RECORD YOUR PASSWORD SOMEWHERE
> `openssl pkcs12 -export -in ./prod/ssl/lf_frontend.crt -inkey ./prod/ssl/lf_frontend.key -name frontend-cert -out ./prod/ssl/lf_frontend.keystore`


### Backend Key/Cert

These keys/certs are used to fit into the greater system structure. They should be trusted by remote OE instances that pull data from this system. 
They will be used as a client cert for the spring boot application, and a server cert for the hapi-fhir-jpaserver
1. Generate your cert and key as `./prod/ssl/lf.crt` and `./prod/ssl/lf.key`
1. Import your certs and keys into `./prod/ssl/lf.keystore`  RECORD YOUR PASSWORD SOMEWHERE
> `openssl pkcs12 -export -in ./prod/ssl/lf.crt -inkey ./prod/ssl/lf.key -name backend-cert -out ./prod/ssl/lf.keystore`


### Trusted certs

This truststore will make sure that all the components trust each other. It is used by the spring boot application, and the hapi-fhir-jpaserver. It must trust the local certs used, as well as the certs (or CA certs) of any application that pulls from this service (such as remote OE instances)

1. Generate your Java truststore as `./prod/ssl/lf.truststore` RECORD YOUR PASSWORD SOMEWHERE
> `keytool -import -alias frontend -file ./prod/ssl/lf.crt -keystore ./prod/ssl/lf.truststore`

> `keytool -import -alias backend -file ./prod/ssl/lf_frontend.crt -keystore ./prod/ssl/lf.truststore`

Repeat for any other certs or CAs that need to be trusted

## Configure

1. Run ./configure.sh
1. Enter all values it prompts for

### Edit ./prod/properties/application.yaml and confirm the following details
1. Hapi.fhir.server_address should point to the hapi fhir store. In cases where there is a load balancer in front of the server that was specified when running configure.sh, this will need to be changed to the ip address behind the load balancer. The cert used for lf.keystore will need to match this address.

### Edit ./locator-form-frontend/.env and set the following properties
1. REACT_APP_RECAPTCHA_SITE_KEY=generated recaptcha site key

### Edit ./prod/properties/locatorform-app.properties and set the following properties
* google.recaptcha.secret
* spring.mail.host
* spring.mail.port
* spring.mail.username
* spring.mail.password
* infohighway.uri
* infohighway.username
* infohighway.password
* org.itech.locator.form.filler.id = The id for the Organization in the CS that is responsible for fulfilling orders created by the locator form Organization/uuid
* org.itech.locator.form.orderer.id = The id for the Organization in the CS that is ordering the orders Organization/uuid
* org.itech.locator.form.requester.person.id = The id of the Practitioner that is requesting the orders (will be parsed by OE on import to fill the requester field(s)) Practitioner/uuid
* org.itech.locator.form.location.id = The id of the Location in the CS that we want orders to be imported from (will be parsed by OE to fill the site field(s)) Location/uuid
* org.itech.locator.form.questionnare.id = The id of the Questionnaire that all QuestionnaireResponses will reference


# Building & Running
1. Run `sudo docker-compose -f docker-compose-production.yml up -d --build`

## Post build config
1. Create a Provider object in the fhirstore so that imported orders will have a requester. Fill in appropriate values
> {
                "resourceType": "Practitioner",
                "id": "<insert uuiid here>",
                   "name": [
                    {
                        "family": "<insert family name>",
                        "given": [
                            "<insert first name>"
                        ]
                    }
                ],
                "telecom": [
                    {
                        "system": "phone",
                        “value”: “<phone-number>”
                    },
                    {
                        "system": "email",
                        “value”: “<insert email>”
                    },
                    {
                        "system": "fax",
                        “value”: “<insert fax>”
                    }
                ]
            }
1. Put object into fhirstore with postman or curl

## Redeploying
1. `git stash `
1. `git pull origin develop`
1. `git stash pop`
1. fix any merge conflicts
1. `git add list-of-conflicted-files`
1. configure any newly added features
1. add any new roles in keycloak (roles are created on startup based on the contents of realm-export.json, but it doesn't re-import when changes are made)







