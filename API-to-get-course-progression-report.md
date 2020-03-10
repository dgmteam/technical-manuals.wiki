_* In order to call these APIs, tenants need to has `access_token` provided by Everlearn. To retrieve these `access_token`, please follow [this guide](https://github.com/dgmteam/technical-manuals/wiki/Authenticate-3rd-party-client)_

## 1. Get progression from list of courses
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/courses/learners`
- Parameters:
  * ids: list of course Ids (or Reference Ids). _In case of single course, just use array with a single Id element_
  * skip: Number of records to skip
  * take: Maximum number of records to take

**Response**
Response from Everlearn will including the following fields:
```
{
   count: number --- Total number of records
   items: --- List of learners' progress information for each course
   {
      courseId: string
      courseReferenceId: string
      learnerId: string
      learningState: enumeration --- ('NotStarted' | 'InProgress' | 'Completed')
      progression: number --- Completion percentage of learner for each course
      earnedPoints: number --- Number of points that learner earned in this course
      totalEarnablePoints: number --- Total number of points can be earned in this course
      timespentOnline: number --- in seconds. Total time spent of learner in this course for Online training
      timespentOffline: number --- in seconds. Total time spent of learner in this course for Offline / Classroom training
      lastAccessDate: DateTime --- Time when learn has their last activitity in this course
   }
}
```

Example:

Request:
```http
POST https://api.everlearn.vn/api/v1/everlearn/reports/courses/learners
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access_token>
Body: {
    ids: ["0e80356b-a017-41db-a9b5-9ceb27523684", "d31beba5-7c68-4ea9-9115-2582b9cfc521"]
    take: 20
    skip: 0
}
```

Response:
```
{
    "count": 27,
    "items": [
        {
            "courseId": "0e80356b-a017-41db-a9b5-9ceb27523684",
            "courseReferenceId": "10001",
            "learnerId": "64e46663-c4c0-4f86-9405-02e145008d1b",
            "progression": "50",
            "learningState": "InProgress",
            "earnedPoints": 50,
            "totalEarnablePoints": 100,
            "timeSpentOnline": 480,
            "timeSpentOffline": 0,
            "lastAccessDate": "2020-02-27T10:57:49.151744Z"
        },
        {
            "courseId": "0e80356b-a017-41db-a9b5-9ceb47523684",
            "courseReferenceId": "10002",
            "learnerId": "64e46663-c4c0-4f86-9405-07e145008d1b",
            "progression": "30",
            "learningState": "Completed",
            "earnedPoints": 30,
            "totalEarnablePoints": 100,
            "timeSpentOnline": 380,
            "timeSpentOffline": 0,
            "lastAccessDate": "2020-02-27T10:57:49.151744Z"
        },
        
    ]
}
```



## 2. Get progression from all courses
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/courses/learners/all`

**Response**
Response from Everlearn will be the same as response from part 1
