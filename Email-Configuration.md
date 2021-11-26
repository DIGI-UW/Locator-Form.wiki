# Spring Mail
We use Spring Mail as our client for SMTP connections

To edit the connection info, edit/add any of the following properties in `prod/properties/locatorform-app.properties`
* spring.mail.host
* spring.mail.username
* spring.mail.password
* spring.mail.properties.mail.transport.protocol
* spring.mail.properties.mail.smtp.port
* spring.mail.properties.mail.smtp.auth
* spring.mail.properties.mail.smtp.starttls.enable
* spring.mail.properties.mail.smtp.starttls.required

# From and BCC
To configure these properties, edit/add any of the following properties in `prod/properties/locatorform-app.properties`
* org.itech.locator.form.email.from
* org.itech.locator.form.email.bcc

# Velocity Mail Templates
To enable the use of Velocity's template service for mail messages, set the following property to `true` in `prod/properties/locatorform-app.properties`
* org.itech.velocity.useVelocity=true

The template message can be changed by opening and editing the file `prod/velocity/traveller_notification_email.vm`. plain text is the default, but if the file starts with `<!DOCTYPE html>` or `<html>` then the content type will be set to text/html

Any and all properties that are submitted to the EDA can be added in the template file with the notation `$locatorForm.propertyName` (ex.  `Hello $locatorForm.firstName` will output `Hello Clarice` if a user named Clarice were to submit the form). For more advanced templating with Velocity, visit [the Velocity user guide](https://velocity.apache.org/engine/1.7/user-guide.html)

For a full list of available properties, consult [Traveller.java](https://github.com/I-TECH-UW/Locator-Form/blob/develop/locator-form-webapp/src/main/java/org/itech/locator/form/webapp/api/dto/Traveller.java) and [LocatoFormDTO.java](https://github.com/I-TECH-UW/Locator-Form/blob/develop/locator-form-webapp/src/main/java/org/itech/locator/form/webapp/api/dto/LocatorFormDTO.java). 

Some commonly used ones are as follows:
* locatorForm.lastName
* locatorForm.firstName
* locatorForm.middleInitial
* locatorForm.title
* locatorForm.dateOfBirth
* locatorForm.arrivalDate
* locatorForm.airlineName
* locatorForm.flightNumber
* locatorForm.seatNumber

# Notes :
After editing `prod/properties/locatorform-app.properties`, the project must be re-launched to take the new parameters (`sudo docker-compose -f docker-compose-production.yml restart`)


