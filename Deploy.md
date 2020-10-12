# Setting up

## SSL 

### Keystore/Truststore
1. Generate your cert and key as `./prod/ssl/openelis.org.crt` and `./prod/ssl/openelis.org.key`
1. Generate your Java keystore from your cert and key as `./prod/ssl/openelis.org.keystore` RECORD  YOUR PASSWORD SOMEWHERE
1. Generate your Java truststore as `./prod/ssl/openelis.org.truststore` and load in your your cert (this is so all the components know to trust one another, and only one another) RECORD  YOUR PASSWORD SOMEWHERE

## Installs 

### Postgres
1. Install Postgres (tested with Postgres 12)
1. Open connection to postgres instance
1. Run `CREATE USER lf_user WITH PASSWORD 'your_password_here';` RECORD  YOUR PASSWORD SOMEWHERE
1. Run `CREATE DATABASE locator_form;` as `lf_user`
1. Run `CREATE SCHEMA locator_form;`
1. Run `CREATE SCHEMA hapi_fhir;`

### Docker
1. Install Docker 
1. Install Docker-compose

## Fhirstore

### Edit hapi.properties
1. Copy `./dev/properties/hapi.properties` to `./prod/properties/hapi.properties`
1. Open `./prod/properties/hapi.properties`
1. Set `server.ssl.key-store-password` to the password for the keystore 
1. Set `server.ssl.key-password` to the password for the key
1. Set `server.ssl.trust-store-password` to the password for the truststore 
1. Set `server_address` to the current server's address on port 8448 (ex. https://testing.openelisci.org:8448/hapi-fhir-jpaserver/fhir/)
1. Set `datasource.url` to your db's url, specifying a schema of hapi_fhir(ex. jdbc:postgresql://testing.openelisci.org:5432/locator_form?currentSchema=hapi_fhir)
1. Set `datasource.username` to lf_user
1. Set `datasource.password` to the value used when setting up the DB

### Edit Server.xml
1. Copy `./dev/tomcat/hapi_server.xml` to `./prod/properties/hapi_server.xml`
1. Set `keystorePass` to your keystore's password
1. Set `truststorePass` to your truststore's password

## Frontend

### Edit .env
1. Open `./locator-form-frontend/.env`
1. Set `REACT_APP_DATA_IMPORT_API` to the current server uri at port 8449 (ex. https://testing.openelisci.org:8449)

### Edit nginx.conf
1. Open `./locator-form-frontend/nginx/nginx.conf`
1. Replace all instances of `host.openelis.org` with the server address  (ex. testing.openelisci.org)

## Backend 

### Edit application.properties
1. Open `./locator-form-webapp/src/main/resources/application.properties`
1. Set `spring.profiles.active` to `prod`

### Edit application-prod.properties
1. Open `./locator-form-webapp/src/main/resources/application-prod.properties`
1. Set `org.itech.cors.allowedOrigins` to `*`
1. Set `server.ssl.key-store-password` to the password for the keystore 
1. Set `server.ssl.key-password` to the password for the key
1. Set `server.ssl.trust-store-password` to the password for the truststore 
1. Set `org.itech.locator.form.fhirstore.uri` to the full uri where the fhirstore is located (ex. 
https://testing.openelisci.org:8448/hapi-fhir-jpaserver/fhir/)
1. Set `spring.mail.host` to your smtp host
1. Set `spring.mail.port` to your smtp port
1. Set `spring.mail.username` to your smtp username
1. Set `infohighway.uri` to the  full uri of the Info Highway (ex. https://infohighway:8448/query/) 
1. Set `infohighway.username` to the username for the Info Highway
1. Set `infohighway.password` to the password for the Info Highway

# Building & Running
1. Run `sudo docker-compose -f docker-compose-production.yml up -d --build`






