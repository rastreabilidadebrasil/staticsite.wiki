# Table of Contents
1. [Example](#example)
2. [Example2](#example2)
3. [Third Example](#third-example)

## Example
## Example2
## Third Example

# Rastreabilidade Brasil
<a id="intro" ></a>
This is the documentation site for R&B medical products track & trace proprietary API.
Version 2.0 of the API is a revamped version and have plenty of new functionality under the hood.
For this version all business rules are processed and applied asynchronously, so that means that in order to verify if the event was properly processed the consumer needs to query the validation services.
Below there is a brief explanation of the flow, but it's straight forward:
* Events are sent to the proper event capture service (registration,state change, aggregation or cancellation)
* The communication is going to be validated for non functional requirements:
    * security 
        - is the consumer properly authenticated with the system (i.e. using the right credentials)
        - does the consumer has the proper authorization (permission) to send events
    * format
        - is the message compliant with the required JSON format
* Once cleared the consumer is going to receive a http 200 status response and a TOKEN that is going to be used to find out if the event was properly processed
* The consumer then needs to query the validation service to find out the status of the event 

    **we suggest a one second delay between the capture service call and the first validation service call**
    
    *For subsequent calls we suggest one second delays before calls until the event was properly processed (failure or success)*
    
    ***Abusive validation calls for the with the same token or non existent tokens (many per second) will cause the consumer IP to be banned for an arbitrary number of minutes, so please make sure to comply with the one second delays between identical calls***

![Alt text](https://www.lucidchart.com/publicSegments/view/aefcf078-f3ef-447a-badb-629870ef3e6e/image.png "API validation flow")
