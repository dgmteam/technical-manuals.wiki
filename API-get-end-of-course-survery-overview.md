_* In order to call these APIs, tenants need to has `access_token` provided by Everlearn. To retrieve these `access_token`, please follow [this guide](https://github.com/dgmteam/technical-manuals/wiki/Authenticate-3rd-party-client)_

## 1. Get end of course survey overview from list of courses and sessions
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/overview`
- Parameters:
  * courseIds: list of course Ids (or Reference Ids). _In case of single course, just use array with a single Id element_
  * sessionIds: list of session Ids (or Reference Ids). _In case of single session, just use array with a single Id element_
  * skip: Number of records to skip
  * take: Maximum number of records to take

**Response**

Response from Everlearn will including the following fields:
```
{
   count: number --- Total number of records
   items: --- List of learners' progress information for each course
   [
   {
      surveyTitle: string
      courseId: string
      sessionId: string
      numberOfQuestions: number --- Total number of questions in survey
      numberOfLearnersHaveStarted: number --- Total number of learners started survey
      numberOfLearnersNotStarted: number ---- Total number of learners not started survey
      numberOfRegistered: number --- Total number of learners registered in session
      numberOfLearnersCompleted: number --- Total number of learners completed survey
      netPromoterScore: number --- Net promoter score
      numberOfDetractors: number --- Number of detractors
      numberOfPassives: number --- Number of passives
      numberOfPromoters: number --- Number of promoters
      lastCompletedDate: datetime --- Time when learner completed survey
   }
   ]
}
```

Example:

Request:
```http
POST https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/overview
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access_token>
Body: {
    courseIds: ["10001"]
    take: 1
    skip: 0
}
```

Response:
```
{
    "count": 27,
    "items": [
        {
            "courseId": "10001",
            "sessionId: "101",
            "surveyTitle": "xxx yyyy"
            "numberOfQuestions": 20
            "numberOfRegistered": 21
            "numberOfLearnersNotStarted": 17
            "numberOfLearnersHaveStarted": 1
            "numberOfLearnersCompleted": 3
            "lastCompletedDate": "2020-04-03T09:56:41.801468Z"
            "netPromoterScore": 0.0
            "numberOfDetractors": 1
            "numberOfPassives": 1
            "numberOfPromoters": 1
        },
    ]
}
```



## 2. Get all end of course survey overview
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/overview/all`
Parameters:

  * skip: Number of records to skip
  * take: Maximum number of records to take

**Response**
Response from Everlearn will be the same as response from part 1
