# Introduction

Argent-GW is a payment gateway that allows businesses and organizations to make bulk payments through mobile money platforms. The current version supports M-PESA. We are working on adding support for Airtel Money and MTN Money.

It provides an easy way for developers and businesses to integrate into a mobile money infrastructure.

# Features

The gateway provides a simple to use json API that allows 3rd Party applications to send disbursement requests and implements a callback mechanism once payment has been processed. 

## Send Cash
Provides the functionality for submitting payment requests through the gateway.

Example:

```
POST /mpesa/b2c/send HTTP/1.1
Host: localhost:8891
Content-Type: application/json
Cache-Control: no-cache

{"to":254728002238,"amount":200,"trace_id":1234561}

Response

{"status":202,"status-msg":"Accepted"}

```

## Check Status
Provides the functionality to check the status of a request.

Example:

```
POST /mpesa/b2c/status HTTP/1.1
Host: localhost:8891
Content-Type: application/json
Cache-Control: no-cache

{"trace_id":12345678}

Response 

{"ext-data":{"to":254728002238,"trace_id":12345678,"result-code":"0","result-desc":"The service request is processed successfully.","transaction-id":"JGG8Q6Z9XZ","transaction-amount":1000,"transaction-timestamp":"2015-07-16 14:44:49.0"},"status":200,"status-msg":"Success"}
```

## Callback
Enables a 3rd Party App to receive result notifications once processing is complete.

Example

```
POST /myapp/result HTTP/1.1
Host: 192.168.3.72:8810
Content-Type: application/json
Cache-Control: no-cache

{"ext-data":{"trace-id":"1234589","result-code":"0","result-desc":"The service request is processed successfully.","transaction-id":"JGC6PI5DA5","transaction-timestamp":"12.07.2015 22:26:10","utility-account-balance":"4568.00"},"status":200,"status-msg":"Success"}}

Response

{"status":"OK"}
```

# Download
The gateway is bundled into a Apache Tomcat container to speed up the deployment process. 

Go to the link below to download:

```
https://bitbucket.org/mckibet/mpesa-b2c/downloads/argent-gw.7z
```

# Pre-requisites
* JAVA 1.7 or later
* Postgresql 9.3 or later (earlier versions have not been tested)

# Installation
* Unzip the bundle to a directory of your choice
* set JAVA_HOME in you environment
* Install Postgresql 
* Setup the database schema using the 'data-source.sql' file in '/conf' directory. 
* Update the gateway configurations in 'b2c.config' file in '/conf' directory.

# Configurations
We'll cover some of the important configurations below. 

NOTE: Values used below DO NOT represent the actual parameter values but are meant to guide.
 
## Database 
```
# Data-source
jdbc-url = jdbc:postgresql://localhost:5432/b2c_test?ApplicationName=mms
jdbc-driver = org.postgresql.Driver
user = 
password = 
```

## M-PESA B2C API configurations
### Broker configs
```
b2c-sp-id = 
b2c-sp-password = 
b2c-service-id = 
```

### Initiator configs
```
b2c-initiator-identifier = test-initiator
b2c-initiator-identifier-type = 11
b2c-intitator-password = test-initiator-password
```

### MPESA Broker Endpoints
```
b2c-request-url = https://testbroker.com:18321/mm/request
b2c-query-transaction-url = https://testbroker.com:18321/queryTransactionService/services/transaction
```

## Argent-GW Endpoints
These are invoked by the MPESA broker.
```
# to submit the result after processing is complete
b2c-result-url = http://mydomain.com:8891/mpesa/result
# to notify the Argent of expired requests
b2c-queue-timeout-url = http://mydomain.com:8891/mpesa/timeout
```

# Support
Incase of any issues please drop me an email on **mckibet@gmail.com**. I will be more than happy to assist.

Apologies for any typos.

Try it today!