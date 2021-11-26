# Summary
Locator-form-webapp is a Spring boot project. It accepts data from locator-form-frontend, parses, validates, and transforms it into usable formats (such as fhir resources, pdf documents, etc) It also comounicates with keycloak for authentication/authorization and also connects to Google's CAPTCHA services. It is built using docker and maven.

# Project Structure

## ./src/main/java/
The java code for the project. Divided into modules based on component first, then type (ie. security > service)

## ./src/main/resources/
The class resources that are used by the project. Of importance are the property files. For information about property file configuration, please visit [here](https://github.com/I-TECH-UW/Locator-Form/wiki/Properties)