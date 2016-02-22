# Table of Contents
1. [Introduction](#introduction)
2. [Communication Protocol](#communication-protocol)
3. [Asynchronous process verification](#asynchronous-process-verification)
4. [Message Flow](#message-flow)
5. [Business Rules](#business-rules)
6. [User Interaction](#user-interaction)
7. [Client System requirements](#client-system-requirements)

## Introduction
This is the documentation site for R&B medical products track & trace proprietary API.
Version 2.0 of the API is a revamped version and have plenty of new functionality under the hood.
* Events are sent to the proper event capture service (registration,state change, aggregation or cancellation)
* Once processed the message will return:
    * http response code 200 for messages that were processed _without_ errors
    * http response code 400 for messages that were processed _with_ errors

## Communication Protocol
RB's API works under http (https://www.w3.org/Protocols/rfc2616/rfc2616-sec6.html) over SSL, meaning that all messages are encrypted with the server public key and can only be read by the server using it's private key. The key authenticity is guaranteed by the certification authority present in the certificate hierarchy.

We abide by the RFC2616 rules and recommendations, worth to quote is HTTP response code:
* 1xx: Informational - Request received, continuing process
* 2xx: Success - The action was successfully received, understood, and accepted
* 3xx: Redirection - Further action must be taken in order to complete the request
* 4xx: Client Error - The request contains bad syntax or cannot be fulfilled or contains business errors
* 5xx: Server Error - The server failed to fulfil an apparently valid request

**IMPLEMENTATION IMPORTANT INFORMATION**

#### 2xx responses
If the messages went through properly you are going to get a 200 code.

#### 4xx responses
*SHOULD NOT BE RETRIED WITHOUT THE PROPER CORRECTIONS*

If you receive a 4xx status code from a request it means one of the following:
* bad JSON format
* authentication Issue - Your authentication information is not valid
* authorization Issue - Although you have successfully authenticated, you are trying to perform an action which you do not have the proper permission
* business rule Issue - (see [business rule](#business-rules))

#### 5xx responses
* 504 Gateway Timeout - *ATTENTION* please see [asynchronous process verification](#asynchronous-process-verification) before retrying
* other 5xx errors - *SHOULD ALWAYS BE RETRIED* We suggest that the message should be retried after a predefined delay (maybe 30 seconds) but that is really up to your implementation requirements - usually means a server availability issue, so you should keep trying to send the messages until they through.

#### Broken connection
* *ATTENTION* please see[asynchronous process verification](#message-flow-and-asynchronous-process-verification) before retrying

## Message Flow and Asynchronous process verification
In the advent of a timeout or a connection failure you need to verify if your message was properly processed or not before sending another message to the system.
Usually chances are that your message were received by our system before the timeout or the connection to break. So the first step would be to check using your client-side-token if the message was received and if it was processed without errors before sending any other message (under the risk of breaking the sacred rule of messaging ordering)

**IMPLEMENTATION IMPORTANT INFORMATION:**
Message ordering is *paramount* so messages with common items (i.e. messages have at least one common item  directly or indirectly affected) should only be send after confirming that the previous message was processed without errors
*Here is an example*: An aggregation message and a quality retention message referring to the same aggregation should be send using the following flow:

1. send aggregation message
2. receive proper acknowledgment that the aggregation message was processed successfully 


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


 


 