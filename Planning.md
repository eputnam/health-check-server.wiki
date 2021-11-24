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
Details about the REST API for the server.
## Endpoints
* /surveys
  * POST
  * GET
* /surveys/:id
  * PATCH
  * GET
* /surveys/:id/response
  * POST

## GET
### Survey
* questions
* surveyId
* team
### Question
* text
* answers