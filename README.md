# EXPERIMENT 5: AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL

## Objective
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## Requirements
* AWS Account
* Web Browser
* Internet Connection
* Amazon S3 access
* AWS CloudTrail

---

## PART A — ACCESS AWS CLOUDTRAIL

### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type `CloudTrail`.
4. Select **AWS CloudTrail**.

![Screenshot 1: AWS CloudTrail Dashboard](PASTE_SCREENSHOT_1_LINK_HERE)

### Step 2: Open Event History
1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page displays information such as:
* Event time
* Username
* Event name
* Event source
* Resource type
* Resource name

![Screenshot 2: CloudTrail Event History](PASTE_SCREENSHOT_2_LINK_HERE)

---

## PART B — ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select an Event
1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and the event record/JSON (`CreateBucket` event).

### Step 4: Analyze the CreateBucket Event
The `CreateBucket` event indicates that an Amazon S3 bucket creation operation occurred.

| Parameter | Observation |
| :--- | :--- |
| **Event Time** | December 01, 2026, 21:50:17 (UTC+05:30) |
| **User Name** | root |
| **Event Name** | CreateBucket |
| **Event Source** | s3.amazonaws.com |
| **AWS Region** | ap-south-1 |
| **Read-only** | false |
| **Error Code** | none |
| **Activity** | S3 bucket creation |

#### Meaning of Important Fields

| Field | Meaning |
| :--- | :--- |
| **Event Time** | Time at which the activity occurred |
| **User Name** | User/identity associated with the activity |
| **Event Name** | AWS operation that was performed |
| **Event Source** | AWS service that generated the event |
| **AWS Region** | Region where the activity occurred |
| **Read-only** | Indicates whether the event was only a read operation or involved a change |
| **Error Code** | Indicates whether an error occurred |

![Screenshot 3: CreateBucket Event Details](PASTE_SCREENSHOT_3_LINK_HERE)

---

## PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT

### Step 5: Select Another Event
1. Return to **CloudTrail → Event history**.
2. Select another event (`AutomatedDefaultVpcCreation` associated with Amazon EC2).
3. Open its details and record the important fields.

### Step 6: Analyze the Second Event

| Parameter | Observation |
| :--- | :--- |
| **Event Time** | October 31, 2026, 10:19:48 (UTC+05:30) |
| **User Name** | - |
| **Event Name** | AutomatedDefaultVpcCreation |
| **Event Source** | ec2.amazonaws.com |
| **AWS Region** | ap-south-1 |
| **Read-only** | false |
| **Error Code** | - |
| **Activity** | Automated default VPC creation |

![Screenshot 4: Second CloudTrail Event Details](PASTE_SCREENSHOT_4_LINK_HERE)

---

## PART D — COMPARE THE EVENTS

### Step 7: Prepare the Audit Comparison

| Parameter | Event 1 | Event 2 |
| :--- | :--- | :--- |
| **Event Time** | December 01, 2026, 21:50:17 (UTC+05:30) | October 31, 2026, 10:19:48 (UTC+05:30) |
| **User Name** | root | - |
| **Event Name** | CreateBucket | AutomatedDefaultVpcCreation |
| **Event Source** | s3.amazonaws.com | ec2.amazonaws.com |
| **AWS Region** | ap-south-1 | ap-south-1 |
| **Read-only** | false | false |
| **Error Code** | none | - |
| **Activity** | S3 bucket creation | Automated VPC creation |

---

## PART E — SECURITY AUDIT ANALYSIS

### Step 8: Identify Who, What, When, Where, and Result

#### Event 1 (`CreateBucket`)
* **WHO?** The AWS root user (B MARLIYA BANU).
* **WHAT?** Created an Amazon S3 bucket (`marliya-cloudtrail-lab-2026`) via the `CreateBucket` API call (`readOnly: false`).
* **WHEN?** December 01, 2026, at 21:50:17 (UTC+05:30).
* **WHERE?** Asia Pacific (Mumbai) Region (`ap-south-1`).
* **RESULT?** The operation succeeded with no error code generated (`Error Code: None`).

#### Event 2 (`AutomatedDefaultVpcCreation`)
* **WHO?** Automated AWS service process triggered by Amazon EC2 (`ec2.amazonaws.com`; User name: `-`).
* **WHAT?** Automatically created the default Virtual Private Cloud (VPC) via `AutomatedDefaultVpcCreation` (`readOnly: false`).
* **WHEN?** October 31, 2026, at 10:19:48 (UTC+05:30).
* **WHERE?** Asia Pacific (Mumbai) Region (`ap-south-1`).
* **RESULT?** The operation succeeded with no error code generated (`Error code: -`).

### Step 9: Prepare the Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| December 01, 2026, 21:50:17 (UTC+05:30) | root | CreateBucket | Amazon S3 | ap-south-1 | false | Success | S3 bucket creation |
| October 31, 2026, 10:19:48 (UTC+05:30) | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-south-1 | false | Success | Automated VPC creation |

![Screenshot 5: Final Audit/Observation Table](PASTE_SCREENSHOT_5_LINK_HERE)

---

## PART F — SCREENSHOTS TO SUBMIT

1. AWS CloudTrail Dashboard
2. CloudTrail Event History
3. CreateBucket Event Details
4. Second CloudTrail Event Details
5. Final Audit/Observation Table

---

## RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
