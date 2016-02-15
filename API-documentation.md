# Table of Contents
1. [Introduction](#introduction)
2. [Communication Protocol](#communication-protocol)
3. [Message Flow](#message-flow)
4. [Business Rules](#business-rules)
5. [User Interaction](#user-interaction)
6. [Client System requirements](#client-system-requirements)

## Introduction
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

## Communication Protocol
RB's API works under http (https://www.w3.org/Protocols/rfc2616/rfc2616-sec6.html) over SSL, meaning that all messages are encrypted with the server public key and can only be read by the server using it's private key. The key authenticity is guaranteed by the certification authority present in the certificate hierarchy.

We abide by the RFC2616 rules and recommendations, worth to quote is HTTP response code:
* 1xx: Informational - Request received, continuing process
* 2xx: Success - The action was successfully received, understood, and accepted
* 3xx: Redirection - Further action must be taken in order to complete the request
* 4xx: Client Error - The request contains bad syntax or cannot be fulfilled
* 5xx: Server Error - The server failed to fullfill an apparently valid request

**IMPLEMENTATION IMPORTANT INFORMATION**

#### 2xx responses
If the messages went through properly you are going to get a 200 code.

#### 4xx responses
*SHOULD NOT BE RETRIED WITHOUT THE PROPER CORRECTIONS*

If you receive a 4xx status code from a request it means one of the following:
* bad JSON format
* authentication Issue - Your authentication information is not valid
* authorization Issue - Although you have successfully authenticated, you are trying to perform an action which you do not have the proper permission

#### 5xx responses
*SHOULD ALWAYS BE RETRIED*

5xx usually means a server availability issue, so you should keep trying to send the messages until they through.

## Message Flow

All the messages are going to be processed asynchronously, so it's a two phase processing:
* *first stage* Message is send to the server and request has security and format validated, client receives a 200 response code with a TOKEN(string) meaning that the message was acknowledge with correct format and security settings (authentication & authorization) - **THE MESSAGE IS NOT PROCESSED AT THIS STAGE**  and will received a _pending_ status
* *second stage* After the acknowledgement is sent to the client, the server will enque the message for business rules processing, this will validade all items (directly and indirectly involved - i.e. an Item inside of an aggregation directly affected) for existence, ownership, chronology and availability (see [business rules](#business-rules)).  Once the message is processed it's status is going to be properly updated (to success or error). Statuses should be monitored by subsequent calls to the event status service (see event status service) providing the received token 

**IMPLEMENTATION IMPORTANT INFORMATION:**
Message ordering is *paramount* so messages with common items (i.e. messages have have at least one common item  directly or indirectly affected) should only be send after confirming that the previous message was correctly processed (both stages)
*Here is an example*: An aggregation message and a quality retention message referring to the same aggregation should be send using the following flow:

1. send aggregation message
2. receive proper acknowledgment that the aggregation message was sent (the token is the receipt)
3. using the token received at the aggregation message perform another call to the event status service (see event status service) and check the event status 
4. keep calling the status service (1 second delay between calls recommended) until the status changed from *pending* to success or error (see event status service)
5. on an error situation you should acted accordingly (see [user interaction](#user-interaction) for details), for instance:
    * message format: message format needs to be fixed 
    * security: contact RB project manager to verify proper credentials
    * business rules: Immediately notify the system user about the problem. see [business rules](#business-rules)

    If an error occur, regardless of the error, *the flow should stop here no further messages that pertains to those items should be send and they should be enqueued*.
6. upon a successful status move over to the next step of the flow.
7. send quality control retention message which referring to the same aggregation
8. using the token received at the aggregation message perform another call to the event status service (see event status service) and check the event status 
9. keep calling the status service (1 second delay between calls recommended) until the status changed from *pending* to success or error (see event status service)

## Business Rules
All send events are asynchronously processed accordingly to these business rules:
* Existence (not applied for registration calls) - The item should be previously registered at RB
* Ownership - The item should be in possession of the event caller, which means that the product should not have a checkout from the user company registered before. (Regarding registration messages the validation is slightly different: the item will be checked for duplication and that if the company has production rights for this GTIN number)
* Chronology - The system is not going to accept messages that have timestamp that are less than the previously last accepted message timestamp, in other words, no event can have a date that is less that the last received and processed event
* Availability - The system is not going to accept messages that have items that are not available (i.e. have been disposed - theft, destruction, quality retention or any other end of life event status)

## User Interaction
**IMPLEMENTATION IMPORTANT INFORMATION:** Any business rule error should be *IMMEDIATELY* notified to the current system user. Business rules infringement are a regulation fault and you want to notified the system user (usually through the system GUI), for instance, if there is an ownership error for an specific aggregation you should tell the user to select another aggregation identifier because this aggregation was previously used and that will be a severe regulation fault to allow the user to continue using the faulty identifier. (aggregations identifiers do expire in a configurable time frame, if the aggregation identifier is expired it's not going to trigger ownership errors).

## Client System requirements
Minimum requirements for any client system to be approved by RB quality standards:
* Have an audit trail of messages sent
* Have reports of currently enqueued messages
* Assure that messages are going to be processed in a orderly manner and that no sequence of messages with common items are going to be send without confirming the successful status of each one before send the next one.
* Will IMMEDIATELY warn the user of a business rule violation
* Will have the proper queue controls to guarantee that in case of server or connectivity issues the messages are going to be properly queued and are going to be send accordingly the common item order rules mentioned above (if an item is present at more then a message the system needs to guarantee that messages are going be send in order and that they will be successfully processed before send the next one)
* Will IMMEDIATELY warn the user that there is a communication issue (server or connectivity) so the user can take the proper actions


 


 