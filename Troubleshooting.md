# Infohighway
If the connection to the infohighway appears to not be working, use the following steps to ensure that you can bring it back up again

## Check that the connection is possible from the server
The following instructions will require the user have ssh access to the server running EDA
1. run `telnet xxx.xxx.xxx.xxx 443`, with the ip address of the infohighway
1. if the connection can't connect, the server cannot reach the infohighway and the network will need to be configured to allow the traffic. Contact a network administrator. If the connection succeeds, proceed to the next point.

## Check that the connection info exists, and is correct
The following instructions will use files on the server and will require the user be able to ssh into the server and has sudo privileges
1. ssh into the server
1. view the contents of the file `~/Locator-Form/prod/properties/locatorform-app.properties`
1. set the property `infohighway.uri=https://infohighway.govmu.org/ih-webservice/soap/query/`
1. set the property `infohighway.username=username` with the proper account username
1. set the property `infohighway.password=password` with the proper account password
1. save the file and run `sudo docker-compose -f docker-compose-production`]
1. if the search still doesn't work, proceed to the next point

## Check that extra_hosts has an entry for infohighway 
The following instructions will use files on the server and will require the user be able to ssh into the server and has sudo privileges
1. ssh into the server 
1. check that `~/Locator-Form/docker-compose-production.yml` has an entry `locator-form.openelis.org`, and that under that property there is an `extra_hosts` property which contains the value `infohighway.govmu.org:xxx.xxx.xxx.xxx` with the proper ip address. Make sure to keep the right indentation on the file is kept.
1. save the file and run `sudo docker-compose -f docker-compose-production up -d --build` in `~/Locator-Form`
1. if the search still doesn't work, proceed to the next point

## Attempt restart
The following instructions will use files on the server and will require the user be able to ssh into the server and has sudo privileges
1. ssh into the server
1. `cd` into `~/Locator-Form`
1. run `sudo docker-compose -f docker-compose-production restart`

