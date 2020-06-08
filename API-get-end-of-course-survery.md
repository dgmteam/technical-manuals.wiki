_* In order to call these APIs, tenants need to has `access_token` provided by Everlearn. To retrieve these `access_token`, please follow [this guide](https://github.com/dgmteam/technical-manuals/wiki/Authenticate-3rd-party-client)_

## 1. Get end of course survey overview from list of courses and sessions
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/overview`
- Parameters:
  * courseIds: list of course Ids. _In case of single course, just use array with a single Id element_
  * sessionIds: list of session Ids. _In case of single session, just use array with a single Id element_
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


## 3. Get end of course survey details by course
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/course`
- Parameters:
  * courseId or courseReferenceId
  * sessionId or sessionReferenceId: Allow nulable

**Response**

Response from Everlearn will including the following fields:
```
[
   {
      surveyTitle: string
      courseId: string
      sessionId: string
      courseReferenceId: string
      sessionReferenceId: string
      courseTitle: string
      sessionTitle: string
      numberOfQuestions: number --- Total number of questions in survey
      numberOfLearnersHaveStarted: number --- Total number of learners started survey
      numberOfLearnersNotStarted: number ---- Total number of learners not started survey
      numberOfRegistered: number --- Total number of learners registered in session
      numberOfLearnersCompleted: number --- Total number of learners completed survey
      netPromoterScore: number --- Net promoter score
      numberOfDetractors: number --- Number of detractors
      numberOfPassives: number --- Number of passives
      numberOfPromoters: number --- Number of promoters
      lastCompletedDate: datetime --- Time when learner completed survey,
      questions: [{ --- List of questions end of course survey
           categoryTitle: string
           content: string --- Question content
           questionType: number --- 1 = Rating, 2 = Score, 3 = MultipleChoice, 4 = Text, 5 = NPS
           npsAnswers: [ ---- List of answers for NPS question
             points: number
             numberOfLearnersSelected: number
           ]
           answers: [ ---- List of answers for question
             {
               id: string
               content: string
               points: number
               numberOfLearnersSelected: number ----- Number of learners selected this answer
             }
          ]
       }],
     "categories": [
            {
                "categoryId": string,
                "totalPoints": number,
                "numberOfLearnersAnswer": number,
                "aggregatePoint": number
            },
        ]
    },
   }
]
```

Example:

Request:
```http
POST https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/course
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access_token>
Body: {
   "courseReferenceId": "ffe061eb-e4ab-49ee-81f2-e3784c613d16"
   "sessionReferenceId": "1acc8ff8-771c-4c8e-8681-16f339663153"
}
```

Response:
```
[
    {
        "courseReferenceId": "ffe061eb-e4ab-49ee-81f2-e3784c613d16",
        "sessionReferenceId": "1acc8ff8-771c-4c8e-8681-16f339663153",
        "courseTitle": "Vấn đề trong công tác quản lý nhân sự",
        "sessionTitle": "Văn hóa ứng xử",
        "numberOfQuestions": 20,
        "numberOfRespondents": 0,
        "numberOfDetractors": 0,
        "numberOfPassives": 0,
        "numberOfPromoters": 0,
        "netPromoterScore": 0.0,
        "detractorRate": 0.0,
        "passiveRate": 0.0,
        "promoterRate": 0.0,
        "numberOfLearners": 21,
        "numberOfStartedLearners": 0,
        "numberOfCompletedLearners": 0,
        "numberOfNotStartedLearners": 21,
        "questions": [
            {
                "categoryTitle": "Satisfaction",
                "content": "How would you rate your overall satisfaction with this course?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "de629698-bbdc-4b55-ac86-8603e9528ba5",
                        "content": "Very dissatisfied",
                        "points": 1
                    },
                    {
                        "id": "2d0fd2c3-1480-4054-a50e-f1379df9cf8e",
                        "content": "Dissatisfied",
                        "points": 2
                    },
                    {
                        "id": "57a1aa15-f8b5-41fb-867e-7cd585bdcd74",
                        "content": "Ok",
                        "points": 3
                    },
                    {
                        "id": "71292730-3a74-4515-935a-04e393d829ae",
                        "content": "Satisfied",
                        "points": 4
                    },
                    {
                        "id": "1ece39c2-ad41-4fec-b5a5-31fe0ad065fb",
                        "content": "Very satisfied",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Engagement",
                "content": "Before taking this course, how much were you interested in its general topic?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "ef68e4cb-0096-40ee-8ce8-683af7963ad3",
                        "content": "Not interested at all",
                        "points": 1
                    },
                    {
                        "id": "3f0ec8a2-335f-4ab3-b4f8-72ffed2307c8",
                        "content": "Not interested",
                        "points": 2
                    },
                    {
                        "id": "c5505612-57be-4ad1-bb18-7bd9401815a2",
                        "content": "Neutral",
                        "points": 3
                    },
                    {
                        "id": "af5c667e-0b0f-4d09-ad1c-3902e35203b4",
                        "content": "Interested",
                        "points": 4
                    },
                    {
                        "id": "b0600bac-3c52-48e1-be34-d4d8426cb3f6",
                        "content": "Very interested",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Impact",
                "content": "How likely are you to apply what you have learned to your job?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "dc0e5da9-360b-4aad-aafb-6fff50fd1bab",
                        "content": "Definitely not",
                        "points": 1
                    },
                    {
                        "id": "1b117180-7956-42bb-8559-1100dea11d3b",
                        "content": "Probably not",
                        "points": 2
                    },
                    {
                        "id": "a18fa02f-a21a-4ce9-8ee2-57adf3076660",
                        "content": "Possibly",
                        "points": 3
                    },
                    {
                        "id": "56cbcdfb-8b41-430c-a8ba-6960e0753eb1",
                        "content": "Probably",
                        "points": 4
                    },
                    {
                        "id": "2e758eaa-7da3-435d-b5c2-edc1e324b584",
                        "content": "Definitely",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Context of use",
                "content": "In what environments did you take this course?",
                "questionType": 3,
                "answers": [
                    {
                        "id": "bc16293a-09b2-4bd0-bbb0-eac6858c482c",
                        "content": "At work",
                        "points": 1
                    },
                    {
                        "id": "b9f2e6fb-ddc6-4a41-b80b-059726bc3d6c",
                        "content": "On the road",
                        "points": 2
                    },
                    {
                        "id": "75546c7e-fada-407a-9b61-e7669c7d5739",
                        "content": "At home",
                        "points": 3
                    },
                    {
                        "id": "29439577-9576-442e-8bc8-025c70056547",
                        "content": "Other",
                        "points": 4
                    }
                ]
            },
            {
                "categoryTitle": "Use of the platform",
                "content": "How would you rate the access to the online course?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "4f3757ec-5d87-42c3-b816-fa156fddd1d0",
                        "content": "Very difficult",
                        "points": 1
                    },
                    {
                        "id": "b2b826c7-5cfa-4c1b-bfef-71bfe93a91d4",
                        "content": "Difficult",
                        "points": 2
                    },
                    {
                        "id": "77fc4dbf-598c-49ea-a819-347fff41ef3a",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "591a828e-2c3a-47ad-920a-c175cc268da0",
                        "content": "Easy",
                        "points": 4
                    },
                    {
                        "id": "d06cbda8-9b83-45b6-a8fe-ba07a94277e4",
                        "content": "Very easy",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Course content",
                "content": "How would you rate the pace of this course?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "19287a6c-c6e2-45a7-aa45-a2782e6de056",
                        "content": "Not appropriate at all",
                        "points": 1
                    },
                    {
                        "id": "35250e9e-bb04-4eb6-b1b1-ac9237661338",
                        "content": "Not really appropriate",
                        "points": 2
                    },
                    {
                        "id": "bfa231dc-bed3-4cd2-bd72-09c47d87411f",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "ed7b78a3-f092-4bcb-82cb-ad46ea38d87c",
                        "content": "Appropriate",
                        "points": 4
                    },
                    {
                        "id": "4866beb7-f96c-40d1-9c2b-4fb31cd1a93e",
                        "content": "Very appropriate",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Improvements",
                "content": "What did you like in the course?",
                "questionType": 4,
                "answers": []
            },
            {
                "categoryTitle": "Net promoter score",
                "content": "On a scale from 0 to 10, how likely are you to recommend this course to a colleague or peer?",
                "questionType": 5,
                "answers": []
            }
        ],
        "categories": [
            {
                "courseReferenceId": "0b42fed0-74a4-4423-9d9d-684c22cc3a4c",
                "sessionReferenceId": "8560709c-2f4e-4409-a6e6-30f3accb09a9",
                "categoryId": "04c2b603-342a-4095-8a71-95d755674e77",
                "totalPoints": 3,
                "numberOfLearnersAnswer": 1,
                "aggregatePoint": 3.0
            },
            {
                "courseReferenceId": "0b42fed0-74a4-4423-9d9d-684c22cc3a4c",
                "sessionReferenceId": "8560709c-2f4e-4409-a6e6-30f3accb09a9",
                "categoryId": "f684502a-2e56-496c-b641-877f4b2d6e72",
                "totalPoints": 3,
                "numberOfLearnersAnswer": 1,
                "aggregatePoint": 3.0
            },
            {
                "courseReferenceId": "0b42fed0-74a4-4423-9d9d-684c22cc3a4c",
                "sessionReferenceId": "8560709c-2f4e-4409-a6e6-30f3accb09a9",
                "categoryId": "84c2b140-f3dc-4c41-8844-f3ab94696143",
                "totalPoints": 3,
                "numberOfLearnersAnswer": 1,
                "aggregatePoint": 3.0
            },
            {
                "courseReferenceId": "0b42fed0-74a4-4423-9d9d-684c22cc3a4c",
                "sessionReferenceId": "8560709c-2f4e-4409-a6e6-30f3accb09a9",
                "categoryId": "1e859ee1-6d73-4262-a7c8-eb812018bd9f",
                "totalPoints": 2,
                "numberOfLearnersAnswer": 1,
                "aggregatePoint": 2.0
            },
            {
                "courseReferenceId": "0b42fed0-74a4-4423-9d9d-684c22cc3a4c",
                "sessionReferenceId": "8560709c-2f4e-4409-a6e6-30f3accb09a9",
                "categoryId": "d0b76ee5-227f-4433-b996-f5d45653bf23",
                "totalPoints": 3,
                "numberOfLearnersAnswer": 1,
                "aggregatePoint": 3.0
            }
        ]
    },
    }
]
```


## 4. Get learners answer the survey by course
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/course/answers/details`
- Parameters:
  * courseId or courseReferenceId
  * sessionId or sessionReferenceId: Allow nulable
  * skip: Number of records to skip
  * take: Maximum number of records to take

**Response**

Response from Everlearn will including the following fields:
```
{
  count: number
  items: [
    {
         courseId: string
         sessionId: string
         courseReferenceId: string
         sessionReferenceId: string
         courseTitle: string
         surveyTitle: string
         sessionTitle: string
         learnerId: string
         learnerReferenceId: string
         learnerFullName: string
         answers: [ --- List of learner's answers 
             {
                questionId: string,
                questionCategoryName: string
                questionType: number --- 1 = Rating, 2 = Score, 3 = MultipleChoice, 4 = Text, 5 = NPS
                answerDate: DateTime
                totalPoints: number --- Sum points of all learners
                numberOfLearnersAnswer: number --- Number of learners answer
                aggregatePoint: number --- Aggregate Point (totalPoints/numberOfLearnersAnswer)
                answer: dynamic --- [MultipleChoice]: List answer ids, [Rating, Score, NPS]: number
                answerDetails: string --- [Text]: Content of learner's answer, [Rating, Score]: Content of selected answer
             }
         ]
    }
  ]      
}

```

Example:

Request:
```http
POST https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/course/answers/details
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access_token>
Body: {
   "courseReferenceId": "ffe061eb-e4ab-49ee-81f2-e3784c613d16"
   "sessionReferenceId": "1acc8ff8-771c-4c8e-8681-16f339663153"
}
```

Response:
```
{
    "count": 1,
    "items": [
        {
            "courseReferenceId": "ffe061eb-e4ab-49ee-81f2-e3784c613d16",
            "sessionReferenceId": "4db3d0b8-1f03-4fed-91b5-41b3c601b0fb",
            "courseTitle": "Vấn đề trong công tác quản lý nhân sự",
            "sessionTitle": "Văn hóa ứng xử",
            "sessionTitle": "if 2",
            "learnerReferenceId": "0f0a8c9f-7df8-4542-b0cb-84d2ba4659ef",
            "learnerFullName": "1998 learner",
            "answers": [
                {
                    "questionTitle": "How would you rate your overall satisfaction with this course?",
                    "questionCategoryName": "Satisfaction",
                    "answerDate": "2020-04-02T05:47:52.2240294Z",
                    "questionType": 1,
                    "totalPoints": 514,
                    "numberOfLearnersAnswer": 129,
                    "aggregatePoint": 3.0,
                    "answer": "2",
                    "answerDetails": "Dissatisfied"
                }
            ]
        }
    ]
}
```



