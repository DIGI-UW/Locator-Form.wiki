We use docker to build and run our services

# locator-form-data
A postgres DB that stores data for auth.openelis.org, and fhir.openelis.org. Contains schema keycloak, hapi_fhir, and locator_form

# fhir.openelis.org
A hapi-fhir-jpaserver that stores fhir objects that are submitted from the locator-form webapp. Access to these resources is permitted only to requests that have a trusted client cert.

# locator-form.openelis.org
A spring boot app that accepts data from the locator-form-frontend, shapes it into fhir resources, and submits those resources to the hapi-fhir-jpaserver

# locator-form-frontend
A react app that collects and submits data to locator-form-webapp. Secured pages will redirect to keycloak for authentication

# auth.openelis.org
Provides authentication/authorization mechanisms for both locator-form-frontend and locator-form.openelis.org

# nginx
Directs client traffic to the appropriate services. (currently only to locator-form-frontend, but this should be expanded to all the client accessible services such as auth.openelis.org and locator-form.openelis.org)



