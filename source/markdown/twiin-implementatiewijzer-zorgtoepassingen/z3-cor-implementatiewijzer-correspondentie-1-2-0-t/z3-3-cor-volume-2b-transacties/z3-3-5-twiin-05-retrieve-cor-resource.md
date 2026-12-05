# Z3.3.5 | Twiin-05 | Retrieve COR Resource

This page is the same as the generic [10.5.5 | Twiin-05 | Retrieve Resource](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md)

This page describes the transaction of the retrieval of the FHIR® resources.

In the communication pattern notified pull these resources are referenced in the input field of the Notification or Workflow Task.   
 These input fields contain valueReference in the input slice: read-available-resource.

<span id="Scope"></span>
<span id="Z3.3.5|Twiin-05|RetrieveCORResource-Scope"></span>

## Scope

![Twiin-5.png](../../../../assets/ea6f40e22206720cd631abf215473728955500867b798dedddd799fc7f9b5469.png)

This transaction supports the request of resources by the Requesting System to the Resource Server.

<span id="Use-Case-Roles"></span>
<span id="Z3.3.5|Twiin-05|RetrieveCORResource-UseCaseRoles"></span>

## Use Case Roles

**Actor:**Requesting GTK

**Role:**Sends a request for a specific resource on behalf of a retrieving user.

In the communication pattern notified pull, this is the Receiving GTK.

**Actor:**Responding GTK

**Role:** Processes the request and responds with the requested resource.

Note: In the communication pattern notified pull, this is the Sending GTK.

<span id="Referenced-Standards"></span>
<span id="Z3.3.5|Twiin-05|RetrieveCORResource-ReferencedStandards"></span>

## Referenced Standards

- HL7® FHIR® standard STU3 [https://hl7.org/fhir/stu3](https://hl7.org/fhir/stu3)

<span id="Messages"></span>
<span id="Z3.3.5|Twiin-05|RetrieveCORResource-Messages"></span>

## Messages

<span id="Request-message"></span>
<span id="Z3.3.5|Twiin-05|RetrieveCORResource-Requestmessage"></span>

### Request message

The requesting GTK wants to obtain the resources that were referenced in the Task. These resources are retrieved using a FHIR® read interaction, i.e. executing an HTTP GET request to the resource servers FHIR® endpoint. If there is a relative path, the input valueReference must be appended to the FHIR® base-url.

```
GET [base]/<ResourceType>/<id>
```

The requesting GTK may provide the HTTP Accept header. Valid values for this header are *application/fhir+json* or *application/fhir+xml*. If none is set, the resource server will use its default.

<span id="Response-message"></span>
<span id="Z3.3.5|Twiin-05|RetrieveCORResource-Responsemessage"></span>

### Response message

The responding GTK returns the resource that is requested.

The payload of this message is the requested FHIR® resource. This message is returned to the requesting GTK.

The media type of the HTTP body must be either *application/fhir+json* or *application/fhir+xml*, based on the Accept header or default response content type.

When an error occurs an OperationOutcome resource must be returned with more details on the reason.

The HTTP response must be accompanied with the correct HTTP status code, e.g.:

- `200` OK - The search was processed and a valid response was returned

- `401` Not Authorized - Authorization is required for the interaction that was attempted

- `404` Not Found - The resource could not be found

- `410` Gone - The resource was deleted

The requesting GTK processes the response according to application defined rules.
