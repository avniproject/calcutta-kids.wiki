# Reports

**1.** [Active Children List](https://github.com/OpenCHS/calcutta-kids/wiki#active-children-list) .  
**2.** [Immunization Due List](https://github.com/OpenCHS/calcutta-kids/wiki#immunization-due-list)

## Active Children List

### Criteria / Logic for data

List of all children enrolled in the child program in a given period by age group (0-6, 7-12, 13-36) and growth status (Normal/Mild, Moderate & Severe).

**Title of Report in Metabase:** [Active Children List](https://reporting.openchs.org/question/319)

### Columns (along with logic for columns except the basic ones):

|Column|Description|
|:--------|-----|
|Full Name|Name of the child|
|MyChi ID|Chi ID of child|
|Mother's Name|Mother's Name|
|Mother's MyChi ID| Mother's MyChi ID|
|Floor|Floor|
|Household Number|Household Number|
|Age Group|Age group (0-6, 7-12, 13-36) |
|Weight for age status| Weight for age status (Normal/Mild – 1, Moderate – 2 & Severe – 3)|


***
## Immunization Due List

### Criteria / Logic for data

List of all children who are due for immunization as of today. When is immunization due?   
An immunization is due if
 - It is not dependent on a previous immunization, and today falls between the due start and end dates. 
 - It is dependent on a previous immunization, the previous immunization is complete, and today falls between due start day and due end day as compared to the actual completion date of the dependent immunization. 
 - It is dependent on a previous immunization that is expired, and the current date has passed the minimum age required for this to be administered and less than the duration for which it can remain due. 

**Title of Report in Metabase:** [Immunization Due List](https://reporting.openchs.org/question/306)

### Columns:

|Column|Description|
|:--------|-----|
|Area||
|MyChi ID||
|Full Name|Name of child|
|Date of Birth|Date of birth of child|
|Address|Address|
|Phone Number|Phone number|
|Mother's Name|Mother's Name|
|Status| Status of immunization (Due, Critical, Overdue or Expired)|
|Vaccinations| List of vaccinations separated by the "|" symbol for this status |
