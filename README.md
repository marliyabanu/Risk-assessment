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
   
<img width="1534" height="776" alt="image" src="https://github.com/user-attachments/assets/051ec582-e6b3-40ba-b93f-e64513add58b" />


<img width="1535" height="776" alt="image" src="https://github.com/user-attachments/assets/13611133-044c-4df4-b06e-f973fdf7d338" />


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
  
<img width="1535" height="780" alt="image" src="https://github.com/user-attachments/assets/8fd15ada-f2b2-496a-93f5-63c5a419f60b" />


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


<img width="1535" height="777" alt="image" src="https://github.com/user-attachments/assets/a749c5bc-b176-453c-ae8a-c319ffe3d617" />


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

<img width="1535" height="777" alt="image" src="https://github.com/user-attachments/assets/ebab4e61-9dd6-4546-8c03-8203418f91e0" />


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



---

## PART F — SCREENSHOTS TO SUBMIT

AWS CloudTrail Dashboard:
<img width="1535" height="776" alt="image" src="https://github.com/user-attachments/assets/13611133-044c-4df4-b06e-f973fdf7d338" />

   
CloudTrail Event History:
<img width="1535" height="780" alt="image" src="https://github.com/user-attachments/assets/8fd15ada-f2b2-496a-93f5-63c5a419f60b" />

   
CreateBucket Event Details:
<img width="1535" height="777" alt="image" src="https://github.com/user-attachments/assets/a749c5bc-b176-453c-ae8a-c319ffe3d617" />


    
 Second CloudTrail Event Details:
 <img width="1535" height="777" alt="image" src="https://github.com/user-attachments/assets/ebab4e61-9dd6-4546-8c03-8203418f91e0" />

 
Final Audit/Observation Table:
| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| December 01, 2026, 21:50:17 (UTC+05:30) | root | CreateBucket | Amazon S3 | ap-south-1 | false | Success | S3 bucket creation |
| October 31, 2026, 10:19:48 (UTC+05:30) | - | AutomatedDefaultVpcCreation | Amazon EC2 | ap-south-1 | false | Success | Automated VPC creation |

---

## RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
