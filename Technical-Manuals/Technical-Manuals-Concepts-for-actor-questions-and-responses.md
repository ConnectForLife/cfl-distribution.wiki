## Staging database


|***concept_id***|***name***|***description***|
| :- | :- | :- |
|165267|panss_1|The same question as in relapse survey question.csv|
|165284|panss_2|The same question as in relapse survey question.csv|
|165281|panss_3|The same question as in relapse survey question.csv|
|165277|panss_4|The same question as in relapse survey question.csv|
|165287|panss_5|The same question as in relapse survey question.csv|
|165288|panss_6|The same question as in relapse survey question.csv|
|165286|panss_7|The same question as in relapse survey question.csv|
|165282|panss_8|The same question as in relapse survey question.csv|
|165285|panss_9|The same question as in relapse survey question.csv|
|165283|panss_10|The same question as in relapse survey question.csv|
|165300|rasp_1|The same question as in relapse survey question.csv|
|165294|rasp_2|The same question as in relapse survey question.csv|
|165303|rasp_3|The same question as in relapse survey question.csv|
|165304|rasp_4|The same question as in relapse survey question.csv|
|165302|rasp_5|The same question as in relapse survey question.csv|
|165301|rasp_6|The same question as in relapse survey question.csv|
|165299|rasp_7|The same question as in relapse survey question.csv|
|165298|rasp_8|The same question as in relapse survey question.csv|
|165307|pgis|The same question as in relapse survey question.csv|
|165291|patient_speechtask_1|The same question as in relapse survey question.csv|
|165271|patient_speechtask_2|The same question as in relapse survey question.csv|
|165290|patient_speechtask_3|The same question as in relapse survey question.csv|
|165312|caregiver_1|The same question as in relapse survey question.csv|
|165297|caregiver_2|The same question as in relapse survey question.csv|
|165272|caregiver_3|The same question as in relapse survey question.csv|
|165314|caregiver_4|The same question as in relapse survey question.csv|
|165309|caregiver_5|The same question as in relapse survey question.csv|
|165315|caregiver_6|The same question as in relapse survey question.csv|
|165293|caregiver_7|The same question as in relapse survey question.csv|
|165266|caregiver_8|The same question as in relapse survey question.csv|
|165313|caregiver_9|The same question as in relapse survey question.csv|
|165306|caregiver_10|The same question as in relapse survey question.csv|
|165280|adherence_feedback_q1|Have you taken your medication?|
|165319|adherence_feedback_a1|Taken on Time|
|165317|adherence_feedback_a2|Taken late|
|165296|adherence_feedback_a3|Not Taken But will take|
|165310|adherence_feedback_a4|will not take|
|165278|health_tip_q1|Do you like the health tip?|
|165270|health_tip_a1|Yes|
|165295|health_tip_a2|No|
|165273|symptom_reporting_q1|Do you have Fever?|
|165268|symptom_reporting_q2|Do you have Vomiting?|
|165275|symptom_reporting_q3|Do you have Nausea?|
|165274|symptom_reporting_q4|Do you have Difficulty breathing?|
|165269|symptom_reporting_a1|Yes|
|165318|symptom_reporting_a2|No|

To get a content of a question (‘concept_description’ table, ‘description’ column) in a Velocity template, we have to use conceptDAO similar as in Health Tip. For example:

```
$question = conceptDAO.getConcept(165267).getDescription().getDescription();
```

Or we can retrieve concept by its name:

```
$question = conceptDAO.getConceptByName(“panss_1”).getDescription().getDescription();
```
