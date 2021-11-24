# DB
## Survey:
* team
* id
* active?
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

# API
## GET
### Survey
* questions
* surveyId
* team
### Question
* text
* answers