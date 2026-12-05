# Z1.3.3 | Twiin-03 | Get BgZ workflow Task

This page is the same as the generic [10.5.3 | Twiin-03 | Get Workflow Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-3-twiin-03-get-workflow-task.md)

This section describes the transaction of the retrieval of the Workflow Task.

If a workflow Task is used, its definitionReference shall be populated and shall reference a valid ActivityDefinition resource.

This reference is used to provide additional context on the expected action and may be used for routing and processing purposes.

The referenced ActivityDefinition may be retrieved by the requesting system using transaction [Twiin-08](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-5-11-twiin-08-get-activitydefinition-plandefinition.md).

The retrieval of the ActivityDefinition is based on the reference provided in the definitionReference element. The requesting system may resolve this reference and perform a FHIR read interaction as specified in [Twiin-08](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-5-11-twiin-08-get-activitydefinition-plandefinition.md).

<span id="Scope"></span>
<span id="Z1.3.3|Twiin-03|GetBgZworkflowTask-Scope"></span>

## Scope

![Twiin-03a.png](../../../../assets/9373abf727a2e5520522cbf77237837cd82d3b64df53eaa4e73899c11a888e62.png)

This transaction supports getting the Workflow Task by the Requesting System at the Resource Server.

<span id="Use-Case-Roles"></span>
<span id="Z1.3.3|Twiin-03|GetBgZworkflowTask-UseCaseRoles"></span>

## Use Case Roles

**Actor:**Requesting GTK

**Role:**Requests the workflow Task on behalf of a requesting user.

**Actor:**Responding GTK

**Role:** Processes the request and responds with the requested resource.

<span id="Referenced-Standards"></span>
<span id="Z1.3.3|Twiin-03|GetBgZworkflowTask-ReferencedStandards"></span>

## Referenced Standards

- HL7® FHIR® standard STU3 [https://hl7.org/fhir/stu3](https://hl7.org/fhir/stu3)

<span id="Messages"></span>
<span id="Z1.3.3|Twiin-03|GetBgZworkflowTask-Messages"></span>

## Messages

<span id="Request-message"></span>
<span id="Z1.3.3|Twiin-03|GetBgZworkflowTask-Requestmessage"></span>

### Request message

The requesting system wants to obtain the workflow Task for information about a known workflow. The workflow Task is retrieved using a the FHIR® read interaction, i.e. executing an HTTP GET request to the Task endpoint of the resource server.

```
GET [base]/Task/[id]
```

The requesting system may provide the HTTP Accept header. Valid values for this header are *application/fhir+json* or *application/fhir+xml*. If none is set, the resource server will use its default.

<span id="Response-message"></span>
<span id="Z1.3.3|Twiin-03|GetBgZworkflowTask-Responsemessage"></span>

### Response message

The resource server returns the workflow Task that is requested.

The payload of this message consists of a [https://hl7.org/fhir/stu3/task.html](https://hl7.org/fhir/stu3/task.html)  resource that contains relevant information to the workflow. This message is returned to the Receiving System.

The media type of the HTTP body must be either *application/fhir+json* or *application/fhir+xml*, based on the Accept header or default response content type.

At this time there is no generic specification of the contents of the workflow Task more specific than the FHIR® specification.

Persistence of the Workflow Task as a FHIR® resource is not necessary.

When an error occurs an OperationOutcome resource must be returned with more details on the reason.

The HTTP response must be accompanied with the correct HTTP status code, e.g.:

- `200` OK – The request is accepted and responded

- `401` Not Authorized - Authorization is required for the interaction that was attempted

- `404` Not Found – The request could not be processed, i.e. the resource with that id doesn’t exist.

- `410` Gone – The request could not be processed, because the resource does not exist anymore.

The requesting system processes the response according to application defined rules.
