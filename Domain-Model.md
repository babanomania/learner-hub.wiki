## Entities

### User

This entity represents a user of the system. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the user |
| Username | The username for the user's account |
| Password | The password for the user's account |
| Email | The email address associated with the user's account |
| Active | A flag indicating whether the user's account is currently active or not |

### Student

This entity represents a student who is enrolled in one or more courses. 
It has the following attributes

| Name | Description |
| -- | -- |
| Id | A unique identifier for the student |
| User | A reference to the User entity representing the student's account |
| Level | A string representing a level user has achieved by completing multiple courses |
| Courses | A collection of Course entities representing the courses the student is enrolled in |

### Instructor

This entity represents a instructor who creates and manages courses. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the instructor |
| User | A reference to the User entity representing the instructor account |
| Courses | A collection of Course entities representing the courses the instructor has created and manages |

### Course

This entity represents a course offered by the system. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the course | 
| Name | The name of the course | 
| Description | A description of the course | 
| Topics | A collection of strings each representing a topic |
| Status | The status of the course, which can be either Public or Protected | 
| Instructor | A reference to the instructor entity who created and manages the course | 
| Students | A collection of Student entities representing the students enrolled in the course | 
| Levels | A collection of CourseLevel value-objects representing all the levels of the course | 
| Assignment | An Assignment value object representing the final assignment in the course |
| Students | A collection of Student entities representing the students enrolled in the course |

### Enrolment
This entity represents a student's enrollment in a course, including their progress in completing the course.
It has the following attributes:

| Name | Description |
| -- | -- | 
| Id | A unique identifier for the enrolment |
| Course | A reference to the Course entity representing the course the student is enrolled in |
| Student | A reference to the Student entity representing the student enrolled in the course |
| CourseProgress | A reference to the collection of CourseProgress entity to track the progress of the student in the course | 
| Completed | A flag indicating whether the student has completed the course |

### InstructorChat

This entity represents a message posted by a user to a student. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the chat |
| Instructor | A reference to the instructor entity who participated in the chat | 
| Student | A reference to the Student entity who participated in the chat |
| LastMessage | The reference to the last InstructorMessage value object send in the chat |

### CourseProgress

This value object representing progress for a student in a course. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the course progress |
| CourseLevel | A reference to the CourseLevel value object representing the progress of the student in the course |
| QuizScore | A number representing the score a student has got for a course level quiz |
| AssignmentUploadPath | A url representing the path where the assignment has been uploaded by the student |
| AssignmentScore | A number representing the score a student has got for a course level assignment |
| Cleared | A boolean flag to mark if a student has cleared the course level | 

### CourseAnalytics

This value object representing analytics for a course. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the course analytics |
| Year | A number representing year |
| WeekNo | A number representing week number in the year 1-52 |
| Instructor | A reference to the Instructor entity |
| Course | A reference to the Course entity |
| Enrolments | A number representing the count of enrolments |

### TendingTopics

This value object representing trending topics. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the tending topics |
| Topic | A string representing a topic |

## Value Objects

### Comment

This entity represents a comment posted by a user on a piece of content in a course. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the comment |
| Content | The content of the comment |
| User | A reference to the User entity representing the user who posted the comment |
| CourseLevel | A reference to the CourseLevel value object representing the course level the comment is associated with |

### LearningResource

This value object represents a learning resource such as a video, document, or image. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the learning resource |
| Name | The name of the learning resource |
| Type | The type of the learning resource (video, document, image) |
| UploadPath | A url representing the path where the learning resource has been uploaded by the instructor |
| Visibility | The visibility of the learning resource, which can be either Public or Private |

### Quiz

This value object represents a quiz associated with a course. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the quiz |
| Name | The name of the quiz |
| Question | The text of the question |
| Options | A collection of strings representing the possible options for the question |
| CorrectOption | The index of the correct option in the Options collection |

### Assignment

This value object represents an assignment associated with a course. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the assignment |
| Name | The name of the assignment |
| Description | A description of the assignment |
| Deadline | The deadline for submitting the assignment in days |

### CourseLevel

This value object represents a level in a course. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the course level | 
| Name | The name of the course level |
| LearningResources | A collection of LearningResources value objects representing the Learning Resources of the course level | 
| Quiz | A reference to the Quiz value object which the course level is associated with |

### InstructorMessage

This entity represents a message posted by a user to a student. 
It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the message |
| Content | The content of the message |
| SendBy | The message is send by either Student or the Instructor | 
| Timestamp | time when the message was sent |

## Aggregates

### StudentAggregate
- User
- Student

### InstructorAggregate
- User
- Instructor

### CourseAggregate
- Course
- LearningResource
- Quiz
- Assignment
- CourseLevel

### EnrolmentAggregate
- Enrolment
- CourseProgress

### LearningAggregate
- Enrolment
- CourseProgress
- Comment

### InstructorChatAggregate
- InstructorMessage
- InstructorChat

## Repositories

### StudentRepository
### InstructorRepository
### CourseRepository
### EnrolmentRepository
### InstructorChatRepository

## Services

### StudentService
- findStudent(Student.id):Student
- listStudents:[Student]
- addStudent(Student):Boolean
- updateStudent(Student):Student

### InstructorService
- findInstructor(Instructor.id):Instructor
- listInstructors:[Instructor]
- addInstructor(Instructor):Boolean
- updateInstructor(Instructor):Instructor

### CourseService
- addCourse(Course):Course
- updateCourse(Course):Course
- deleteCourse(Course):Course
- listCoursesByInstructor(Instructor.id,filter):[Course]
- listLevels(Course.id):[CourseLevel]
- addLevel(Course.id,CourseLevel):Course
- updateLevel(Course.id,CourseLevel):CourseLevel
- removeLevel(Course.id,CourseLevel):Course
- listLearningResources(CourseLevel.id): [LearningResource]
- addLearningResource(CourseLevel.id,LearningResource): [LearningResource]
- updateLearningResource(CourseLevel.id,LearningResource): LearningResource
- removeLearningResource(CourseLevel.id,LearningResource.id): [LearningResource]
- addQuiz(CourseLevel.id,Quiz): [Quiz]
- updateQuiz(CourseLevel.id,Quiz): Quiz
- removeQuiz(CourseLevel.id,Quiz.id): [Quiz]
- addQuizQuestion(CourseLevel.id,Question): Quiz
- updateQuizQuestion(CourseLevel.id,Question.id): Question
- removeQuizQuestion(CourseLevel.id,Question.id): Quiz
- addAssessment(CourseLevel.id,Assessment): [Quiz]
- updateAssessment(CourseLevel.id,Assessment): Assessment
- removeAssessment(CourseLevel.id,Assessment): [Quiz]

### EnrolmentService
- listEnrolments(Student.id,filter):[Enrolment]
- enrolCourse(Course.id,Student.id):Enrolment
- unrollCourse(Course.id,Student.id):Enrolment

### LearningService
- courseProgress(Course.id,Student.id):CourseProgress
- answerQuizQuestion(CourseLevel.id,Question.id,answer,Student.id):CourseProgress
- uploadAssignment(CourseLevel.id,Student.id,uploadPath):CourseProgress
- updateAssignmentScore(CourseLevel.id,Student.id,score):CourseProgress
- listComments(CourseLevel.id):[Comment]
- addStudentComment(Comment,CourseLevel.id,Student.id):[Comment]
- addInstructorComment(Comment,CourseLevel.id,Instructor.id):[Comment]
- deleteComment(Comment.id,CourseLevel.id):[Comment]

### InstructorHelpService
 - chatHistory(filter):[InstructorChat]
 - chatMessages(InstructorChat.id,filter):[InstructorMessage]
 - sendMessage(InstructorChat.id,InstructorMessage):Boolean

### AnalyticsService
 - recommendedCourses(Student.id):[Course]
 - trendingTopics(Student.id):[String]
 - topInstructors(Student.id):[Instructor]
 - usageReportForInstructor(Instructor.id):[-]
 - usageReportForCourse(Course.id):[-]
 - usageReportForStudent(Student.id):[-]

