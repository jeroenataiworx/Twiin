# Z3.2.1.1 | COR - Data interactions

Original page can be found at: [10.3.1.1 Notified Pull - Data interactions](../../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md)

This chapter describes all relevant interactions for the Notified Pull interaction sequence on data level.

<span id="Notified-Pull-interaction-sequence"></span>
<span id="Z3.2.1.1|COR-Datainteractions-NotifiedPullinteractionsequence"></span>

## Notified Pull interaction sequence

All relevant interactions for the Notified Pull interaction sequence on data level are displayed in the sequence diagram below.

![image-20230718-084330.png](../../../../../assets/3077939e979b82a962c95205fa49872e19801752c85677521a2318a885a0e751.png)

Description of the interactions in this sequence diagram:

| **Steps** ; | **Description** ; |
| --- | --- |
| 1 ; | If the Notified Pull is part of a managed workflow involving both the Sending Organization and the Receiving Organization, and this workflow specifies the creation of a FHIR ‘workflow task’ at the sending system, then the flow starts with a creation of this task on the sending system. See [Notification Task vs Workflow Task](../../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md#Notification-Task-vs-Workflow-Task) for additional details. ; |
| 2-3 ; | The sending system invites the receiving system to perform one or more Pull interactions (FHIR requests) by sending a FHIR task resource ('notification task') to the receiving system using a FHIR create interaction. ;   The receiving system processes the invitation and sends a technical response to complete the create interaction. ;   See [10.5.1 \| Twiin-01 \| Send Notification Task](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) for a detailed description. ; |
| 4-5 ; | When the data set for which a notification message has been sent is updated in the sending system, the sending system must inform the receiving system about this update by sending a new notification message. ;   The receiving system processes the invitation and sends a technical response to complete the create interaction. ;   See [10.5.1 \| Twiin-01 \| Send Notification Task](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) for a detailed description. ; |
| 6-7 ; | The ‘cancellation by Sending Organization’ option provides a means for the sending system to cancel or revoke an erroneously created notification. The sending system communicates the cancellation to the receiving system by sending an updated notification task to the receiving system using a FHIR conditional update interaction. ;   The receiving system processes the interaction and sends a technical response to complete the conditional update interaction. ;   See [10.5.2 \| Twiin-02 \| Cancel Notification Task](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-2-twiin-02-cancel-notification-task.md) for a detailed description. ; |
| 8-9 ; | The receiving system extracts the intended FHIR requests from the notification task listed in Task.input:read-available-resource and Task.input:query-available-resources. Subsequently, the receiving system initiates these FHIR requests and processes the responses. ;   See [10.5.5 \| Twiin-05 \| Retrieve Resource](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md) for a detailed description for the retrieval of resources referenced in Task.input:read-available-resources. ;   See [10.5.4 \| Twiin-04 \| Search Resource(s)](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-4-twiin-04-search-resource-s.md) for a detailed description for the retrieval of resources referenced in Task.input:query-available-resources. ; |
| 10-11 ; | In case that the notification task contains an indication that there is a workflow task at the sending system that contains additional FHIR requests (i.e. when Task.input:get-worflow-task.valueBoolean is true), the receiving system requests the workflow task at the sending system. ;   See [10.5.3 \| Twiin-03 \| Get Workflow Task](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-3-twiin-03-get-workflow-task.md) ; |
| 12-13 ; | The receiving system extracts the intended FHIR requests from the workflow task. Subsequently, the receiving system initiates these FHIR requests and processes the responses. ;   See [10.5.5 \| Twiin-05 \| Retrieve Resource](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md) for a detailed description for the retrieval of resources referenced in Task.input:read-available-resources. ;   See [10.5.4 \| Twiin-04 \| Search Resource(s)](../../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-4-twiin-04-search-resource-s.md) for a detailed description for the retrieval of resources referenced in Task.input:query-available-resources. ; |

<span id="Notification-task-vs-workflow-task"></span>
<span id="Z3.2.1.1|COR-Datainteractions-Notificationtaskvsworkflowtask"></span>

## Notification task vs workflow task

The FHIR task resource used in the notification payload is not meant to track the status of a workflow or healthcare process that initiated the data exchange. When the data that is exchanged using the Notified Pull pattern serves for instance a patient referral or transfer, the status of that process should be tracked using a separate FHIR task resource that is maintained and hosted by the initiator of that process, i.e. the sending system. To keep a clear distinction between these two task resources, the task resource used as notification payload is referred to as the ‘notification task’, while the task resource that is used to track a healthcare process or workflow is referred to as a ‘workflow task’. The notification task is sent from the sending system to the receiving system using a Push interaction (HTTP POST or PUT), while the workflow task is hosted at the sending system, and can be requested by the receiving system using a Pull interaction.

The use of a notification task as notification payload does not require the presence of a workflow task, but when a Notification task is sent in the context of a workflow that is maintained by the initiator of that workflow using a workflow task, the notification task MUST contain a reference to that workflow task.

<span id="Availability-of-BSN"></span>
<span id="Z3.2.1.1|COR-Datainteractions-AvailabilityofBSN"></span>

## Availability of BSN

For correct handling the BSN should be available as soon as possible, when this is legally required. The sending system has two possibilities:

- The BSN is sent in the[authorization assertion](../../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-5-tta-fhir-authentication-authorization.md) used in the access token request before sending the notification task.

- The BSN is made available through the workflow task resource which is referenced in the basedOn attribute of the notification task resource. The workflow task resource must have a for reference with the identifier filled with the BSN.

The receiving system must support both. Since both variants are possible for the sending system to use, both must be supported by the receiving system, to be able to process from any sending system.
