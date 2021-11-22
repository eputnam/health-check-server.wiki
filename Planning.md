# Tables
## Survey:
* team
* id
* responseURL • active?
* endTime
## Question:
* id
* text
surveyId
## Response:
* surveyId
* questionId
* answer (int)
* userId (generated UUID stored in the browser to prevent duplicate responses)