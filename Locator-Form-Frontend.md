# Summary

Locator-Form-Frontend is a client facing React application that provides the views/functionality that is presented to users. We use many react libraries to provide this functionality. Of note are: Formik, Yup, React-intl, Material-UI, React-select, Fontawesome, React-router, React-google-recaptcha, and Keycloak-js

This application communicates with the locator-form-webapp, and keycloak for the full functionality of the service. It is built by docker and served by nginx.

# Project Structure
## ./node_modules/
contains all the libraries that are installed via npm for the project

## ./public/
Static resources that are used by the application. Retrievable by the react app by requestiong resources from the base of the server

## ./src/
The source code for the react application

### ./src/components/
The react components we use for the application. Individual elements that can be output to the user.

#### ./src/components/data/
Larger data structures, or data structures that are used in more than one place in the react app (ie. the list of countries)

#### ./src/components/formModel/
Data relating to the form such as initial values, and validation

#### ./src/components/formSteps/
Views for the steps that are displayed to users for the EDA

#### ./src/components/inputs/
React components relating to the inputs, bridging functionality between input libraries, native HTML inputs, and Formik.

#### ./src/components/layout/
React components relating to the structure of the webpage, and the general styling of it.

#### ./src/components/security/
React components relating to the security of the application# ### 

### ./src/i18n/
Internationalization files for the project. Each file should be of the format `locale.json` where `locale` is the language that is being supplied. The file is contains a json object of the format `{"message.key": "message.value"}`





