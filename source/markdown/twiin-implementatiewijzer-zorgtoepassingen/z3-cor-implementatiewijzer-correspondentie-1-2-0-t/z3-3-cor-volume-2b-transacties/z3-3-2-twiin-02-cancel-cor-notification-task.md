# Z3.3.2 | Twiin-02 | Cancel COR Notification Task

This page is the same as the generic [10.5.2 | Twiin-02 | Cancel Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-2-twiin-02-cancel-notification-task.md)

This section describes the transaction needed for the cancellation of the notification.

<span id="Scope"></span>
<span id="Z3.3.2|Twiin-02|CancelCORNotificationTask-Scope"></span>

## Scope

![Twiin-02.png](../../../../assets/0fd4cce084620032c87126c606c4367cea13c3f0915fe9d0ff92576b2134e8ad.png)

This transaction delivers a cancellation notification from the Sending GTK to the Receiving GTK based on the specified referral. Twiin only requires that a GTK can receive this message, sending and processing the message is optional.

| **Actor** ; | **Sending Twiin-02** ; | **Receiving Twiin-02** ; | **Processing Twiin-02** ; |
| --- | --- | --- | --- |
| Sending GTK ; | Optional ; | N/A ; | N/A ; |
| Receiving GTK ; | N/A ; | Mandatory ; | Optional ; |

<span id="Use-Case-Roles"></span>
<span id="Z3.3.2|Twiin-02|CancelCORNotificationTask-UseCaseRoles"></span>

## Use Case Roles

**Actor:**Sending GTK

**Role:**Sends Cancellation Notification Tasks on behalf of a referring user.

**Actor:**Receiving GTK

**Role:** Receives and processes Cancellation Notification Tasks

<span id="Referenced-Standards"></span>
<span id="Z3.3.2|Twiin-02|CancelCORNotificationTask-ReferencedStandards"></span>

## Referenced Standards

- HL7® FHIR® standard STU3 [https://hl7.org/fhir/stu3](https://hl7.org/fhir/stu3)

<span id="Messages"></span>
<span id="Z3.3.2|Twiin-02|CancelCORNotificationTask-Messages"></span>

## Messages

<span id="Request-message"></span>
<span id="Z3.3.2|Twiin-02|CancelCORNotificationTask-Requestmessage"></span>

### Request message

The Notification Cancellation request message is sent when the Sending GTK needs to send a cancellation of a previous Notification to the Receiving GTK. Just as the Notification message, the payload of this message consists of a FHIR® STU3 Task resource.

The Sending GTK can cancel a previous Notification using a [conditional update](http://hl7.org/fhir/stu3/http.html#cond-update) interaction on the Task that represents that previous Notification. This is done by sending an HTTP PUT request to the Task endpoint of the Receiving GTK, where the value of Task.identifier of that previous Notification is included in the query parameters of the PUT request.

The media type of the HTTP body must be either *application/fhir+json* or *application/fhir+xml*.

When generating the Notification Cancellation message, the Sending GTK must set the Task attributes as specified in the table below. For complete information on constructing a FHIR® Task Resource, see [https://hl7.org/fhir/stu3/task.html](https://hl7.org/fhir/stu3/task.html) .

| **Attribute** ; | **Card.** ; | **Description** ; |
| --- | --- | --- |
| identifier ; | **1**..**1** ; | Business identifier of the Notification Task; the value of this identifier must be equal to the value of the identifier of the Notification Task that is to be cancelled. ; |
| status ; | 1..1 ; | The state communicated by this event. ; Fixed value: ;     cancelled ; |
| intent ; | 1..1 ; | Indicates the "level" of actionability associated with the Task[[1]](z3-3-2-twiin-02-cancel-cor-notification-task.md). ; Preferred value: ;     proposal ;       See also: [https://hl7.org/fhir/stu3/valueset-request-intent.html](https://hl7.org/fhir/stu3/valueset-request-intent.html) ; |
| code.coding ; | **1**..1 ; | A code briefly describing what the task involves: ;     system = "http://fhir.twiin.nl/fhir/CodeSystem/TaskCode" ;     code = "pull-notification" ; |

In the absence of a reference to the patient (for example, within the Workflow Task), the token request for this cancellation SHALL include the patient’s BSN within the assertion.

The Receiving GTK must accept both media types *application/fhir+json* and *application/fhir+xml*.

On receipt of the submission, the Receiving GTK must validate the resource and respond to the cancellation message according to the requirements specified in [Notification response](z3-3-2-twiin-02-cancel-cor-notification-task.md).

The Notification SHOULD trigger an event in the Receiving GTK to cancel any intended Pull interaction.

Persistence of the Notification Task as a FHIR® resource is not necessary.

<span id="Notification-response"></span>
<span id="Z3.3.2|Twiin-02|CancelCORNotificationTask-Notificationresponse"></span>

### Notification response

This message must be provided when a success or error condition needs to be communicated in response to an inbound [Notification message](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-2-twiin-02-cancel-notification-task.md#Notification-message). Success is only indicated once the Notification is received and completely processed.

To enable the Sending GTK to know the outcome of technical / syntactic processing of the Notification Task, the Receiving GTK must return either an empty body or an OperationOutcome resource. This body must be accompanied with the correct HTTP status code, e.g.:

- 200 OK – Notification received and not persisted.

- 201 Created – Notification received and persisted. In this case http-headers Location and Etag should be filled.

- 400 Bad Request – Notification could not be parsed or failed basic FHIR® validation rules.

- 404 Not Found – Resource type not supported, or wrong endpoint.

- 412 Precondition Failed – The processing of the Notification Task could not be finished, since the criteria were not selective enough.

- 422 Unprocessable Entity – The Notification Task resource violated applicable server business rules. This should be accompanied by an OperationOutcome resource providing additional detail.

The Sending GTK processes the response according to application defined rules.
