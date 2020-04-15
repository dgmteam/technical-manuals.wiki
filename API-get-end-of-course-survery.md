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
  * courseId (or courseReferenceId): Course Id 
  * sessionId (or sessionReferenceId): Allow nulable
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
      questions: {
           categoryTitle: string
           content: string
           questionType: enum
           answers: [
             {
               id: string
               content: string
               points: number
             }
          ]
       }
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
   "courseReferenceId": "ffe061eb-e4ab-49ee-81f2-e3784c613d16",
   "sessionReferenceId": "1acc8ff8-771c-4c8e-8681-16f339663153",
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
                "categoryTitle": "Satisfaction",
                "content": "Rating",
                "questionType": 1,
                "answers": [
                    {
                        "id": "9f754308-b730-4a2c-9b8a-ba9a48c236ac",
                        "content": "1",
                        "points": 1
                    },
                    {
                        "id": "c1feea7a-21e7-4808-bbd5-f8b5be2c4563",
                        "content": "2",
                        "points": 2
                    },
                    {
                        "id": "893198aa-e834-40da-8e38-92120b3926c0",
                        "content": "3",
                        "points": 3
                    }
                ]
            },
            {
                "categoryTitle": "Satisfaction",
                "content": "Score",
                "questionType": 2,
                "answers": [
                    {
                        "id": "172ba969-df1e-4025-897c-2ef9b24826db",
                        "content": "1",
                        "points": 1
                    },
                    {
                        "id": "51d964d1-37ec-4b6d-b24d-ffda2a2deb77",
                        "content": "2",
                        "points": 2
                    },
                    {
                        "id": "2f5c4e29-e8a7-4a27-ad21-ecfbc3fd7318",
                        "content": "3",
                        "points": 3
                    }
                ]
            },
            {
                "categoryTitle": "Satisfaction",
                "content": "Multiple choice",
                "questionType": 3,
                "answers": [
                    {
                        "id": "3b7bf062-7906-48d2-be42-605df1eb0369",
                        "content": "1",
                        "points": 1
                    },
                    {
                        "id": "b83ebb9a-aa1d-466f-9c0b-1797c31cf9d9",
                        "content": "2",
                        "points": 2
                    },
                    {
                        "id": "d718e7be-f63c-48ec-a7fb-500875146595",
                        "content": "3",
                        "points": 3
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
                "categoryTitle": "Engagement",
                "content": "After this course, did your interest in this topic increase?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "a7dd4dfb-f47d-4fce-b860-4f874df751a5",
                        "content": "Not at all",
                        "points": 1
                    },
                    {
                        "id": "526b0c5a-9c9d-4145-acf5-b55f886b17dd",
                        "content": "Not so much",
                        "points": 2
                    },
                    {
                        "id": "2380f7d0-7ad6-4e2b-9513-0f6f7dfe7336",
                        "content": "Neutral",
                        "points": 3
                    },
                    {
                        "id": "3311ef0d-3af2-42dc-9ff6-0ce857999764",
                        "content": "It did increase",
                        "points": 4
                    },
                    {
                        "id": "35148b93-acfe-4118-a636-cfe48cc9ce9e",
                        "content": "It did increase a lot",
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
                "categoryTitle": "Impact",
                "content": "What impact will this course have on your daily work?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "d33c0e60-2b4e-481c-97df-95a2e898b1cb",
                        "content": "No impact at all",
                        "points": 1
                    },
                    {
                        "id": "c8474267-3639-4db1-9242-af7c8de592b0",
                        "content": "No real impact",
                        "points": 2
                    },
                    {
                        "id": "106344ac-5f0d-4971-bd91-434e3e374367",
                        "content": "Not sure at this stage",
                        "points": 3
                    },
                    {
                        "id": "4d667822-e709-4ee1-a187-107e136c908c",
                        "content": "A certain impact",
                        "points": 4
                    },
                    {
                        "id": "189b1ee2-9fce-4664-bc79-e980cc2f50da",
                        "content": "A big impact",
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
                "categoryTitle": "Use of the platform",
                "content": "How user-friendly was the interface?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "cb53cdb4-ff6a-4a24-977b-ceef329edde6",
                        "content": "Not user-friendly at all",
                        "points": 1
                    },
                    {
                        "id": "d7728131-95d3-49b7-bc8b-434b67b0045b",
                        "content": "Not really user-friendly",
                        "points": 2
                    },
                    {
                        "id": "9321e6b9-28e2-4a7c-9e5d-36b76d31f12e",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "4d579094-99a4-441a-832d-7d8c8ac5b4f3",
                        "content": "Quite user-friendly",
                        "points": 4
                    },
                    {
                        "id": "b7699202-944a-40ec-ab38-0f8ba84020e4",
                        "content": "Very user-friendly",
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
                "categoryTitle": "Course content",
                "content": "10. How would you rate the difficulty of this course?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "69305774-64e6-413f-8241-5e73366ec0fd",
                        "content": "Not appropriate at all",
                        "points": 1
                    },
                    {
                        "id": "e20d2171-d6a0-4378-973f-c77a38e5b0c3",
                        "content": "Not really appropriate",
                        "points": 2
                    },
                    {
                        "id": "505a4802-5022-439f-aade-b71dc926f5a1",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "138abab9-6397-4392-bc7d-2c68982126b7",
                        "content": "Appropriate",
                        "points": 4
                    },
                    {
                        "id": "25459c00-3787-4742-a68e-d1458d4d528f",
                        "content": "Very appropriate",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Course content",
                "content": "How would you rate the amount of activities in this course?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "5c98cf86-0608-466f-bdd3-a0e9c483edd6",
                        "content": "Not appropriate at all",
                        "points": 1
                    },
                    {
                        "id": "f2062349-f5bf-4f12-9909-45d12b60b1ef",
                        "content": "Not really appropriate",
                        "points": 2
                    },
                    {
                        "id": "6cae4e88-32be-4a48-a82f-3231cd5acd52",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "d822c1f9-0c85-48a0-bbb0-19924c14510e",
                        "content": "Appropriate",
                        "points": 4
                    },
                    {
                        "id": "4df4425f-f3ad-4f0f-b16b-66b94f4df230",
                        "content": "Very appropriate",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Course content",
                "content": "How would you rate the structure of this course?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "80b1e429-d0ba-477f-abec-1d4e926225f2",
                        "content": "Not appropriate at all",
                        "points": 1
                    },
                    {
                        "id": "29e3aaaa-f48a-49e1-9a54-56f04ca387c5",
                        "content": "Not really appropriate",
                        "points": 2
                    },
                    {
                        "id": "a61650a9-98c4-464c-b6e6-c26e11ca9aa4",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "9e109b4d-6c83-4f82-bd26-eada89c9abff",
                        "content": "Appropriate",
                        "points": 4
                    },
                    {
                        "id": "c407adb4-cc70-46de-95c3-7dfd2e03ea1f",
                        "content": "Very appropriate",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Course content",
                "content": "How would you rate the content relevance?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "f7a8566b-d4d6-4d38-99cf-5382db52b254",
                        "content": "Not appropriate at all",
                        "points": 1
                    },
                    {
                        "id": "8168aca5-b7f5-4a83-9c76-4a2c60ef8a91",
                        "content": "Not really appropriate",
                        "points": 2
                    },
                    {
                        "id": "90b8d0cb-b2c8-4bd9-af38-8c0415a3dd3c",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "63007893-3946-46b8-af67-7ac13383076b",
                        "content": "Appropriate",
                        "points": 4
                    },
                    {
                        "id": "de6f3cbc-3748-435d-baf5-41d6c19bcd84",
                        "content": "Very appropriate",
                        "points": 5
                    }
                ]
            },
            {
                "categoryTitle": "Course content",
                "content": "How would you rate the look and feel of the course content?",
                "questionType": 1,
                "answers": [
                    {
                        "id": "167f8d40-c6e2-4776-95bb-fdd8940c884e",
                        "content": "Not appropriate at all",
                        "points": 1
                    },
                    {
                        "id": "71f13427-51b7-46ae-84ab-60a85c50530c",
                        "content": "Not really appropriate",
                        "points": 2
                    },
                    {
                        "id": "6fe90163-9b2c-450d-bec6-abdda5fa9db7",
                        "content": "OK",
                        "points": 3
                    },
                    {
                        "id": "cb2e5f01-2232-485d-96ee-89179eed5354",
                        "content": "Appropriate",
                        "points": 4
                    },
                    {
                        "id": "d2a40e0d-4b88-4d87-8786-3c18cf3a7eef",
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
                "categoryTitle": "Improvements",
                "content": "Do you have any suggestion to help us improve the course?",
                "questionType": 4,
                "answers": []
            },
            {
                "categoryTitle": "Net promoter score",
                "content": "On a scale from 0 to 10, how likely are you to recommend this course to a colleague or peer?",
                "questionType": 5,
                "answers": []
            }
        ]
    }
]
```


## 4. Get learners answer the survey by course
**Request**
- Method: `POST`
- URL: `https://api.everlearn.vn/api/v1/everlearn/external/reports/end-of-course-survey/course/answers/details`
- Parameters:
  * courseId (or courseReferenceId): Course Id 
  * sessionId (or sessionReferenceId): Allow nulable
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
         answers: [
             {
                questionId: string,
                questionCategoryName: string
                questionType: number
                answerDate: DateTime
                answer: dynamic
                answerDetails: string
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
   "courseReferenceId": "ffe061eb-e4ab-49ee-81f2-e3784c613d16",
   "sessionReferenceId": "1acc8ff8-771c-4c8e-8681-16f339663153",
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
                    "answer": "2",
                    "answerDetails": "Dissatisfied"
                }
            ]
        }
    ]
}
```



