# General
## What is the purpose of this app?
Team Health Check (that I named just now) is an app where teams can go, during their retrospectives, to provide feedback on a set of questions that are meant to measure the team's health.
## What is the target audience?
Engineering teams at Puppet
## 


# DB
## Survey:
* team
* id
* active?
* endTime
## Question:
* id
* text
* surveyId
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
    * for creating a new survey, should return a URL to the new survey
* /surveys/:id
  * PATCH
    * for setting the survey to non-active when it's completed
  * GET
    * for getting an individual survey for the result page
* /surveys/:id/response
  * POST
    * for submitting a response
* /teams
  * GET
    * for getting the list of teams, just a proxy for github

## GET
### Survey
* questions
* surveyId
* team
### Question
* text
* answers