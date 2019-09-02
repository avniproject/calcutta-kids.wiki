Visit schedule works as follow:


|Form|Schedule|Overdue|On Cancel|On Unplanned|
|:---|--------|-------|---------|------------|
|ANC GMP|22nd of the `month`|1st of `next month`|Schedule next visit on 22nd of `next month`|Schedule next visit in next month (Scenario: The visit was already scheduled but ignored and an unplanned visit is done)|
|ANC Home Visit|1st of the `month`|22nd of the `month`|Schedule next visit on 1st of `next month`|Schedule next visit on 1st of `next month`|
|ANC Doctor Checkup|NA|NA|NA|Schedule next visit on followup date if followup date is given by doctor|
|ANC Doctor Checkup (Followup)|Schedule on followup date given by doctor|After 3 days of visit scheduled|Nothing|NA|
|Doctor Visit Followup at Home|After 3 days of ANC doctor checkup visit|After 2 days of visit schedule|NA|NA|
|Delivery|NA|NA|NA|Schedule PNC 1|
|PNC 1|On Delivery Form|After 7 days|Nothing|Nothing|
|PNC 2|After 7 days of PNC1|After 7 days|Nothing|Nothing|
|Abortion|NA|NA|NA| Schedule First Post-abortion visit immediately|
|First Post Abortion Home Visit|On abortion form|After 7 days|Schedule second Post-abortion visit immediately|Schedule second post-abortion visit immediately|
|Second Post Abortion Home Visit|On First Post Abortion Home Visit|After 7 days|Schedule third post-abortion visit after 14 days|Schedule third post-abortion visit after 14 days|
|Third Post Abortion Home Visit|After 14 days of second Post Abortion Home Visit|After 7 days|Nothing|Nothing|
