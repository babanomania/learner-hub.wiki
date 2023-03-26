## Entities

### User

This entity represents a user of the system. It has the following attributes:

| Name | Description |
| -- | -- |
|Id| A unique identifier for the user|
|Username| The username for the user's account|
|Password| The password for the user's account|
|Email| The email address associated with the user's account|
|Active|A flag indicating whether the user's account is currently active or not|


### Student

This entity represents a student who is enrolled in one or more courses. It has the following attributes

| Name | Description |
| -- | -- |
| Id | A unique identifier for the student |
| User | A reference to the User entity representing the student's account |
| Courses | A collection of Course entities representing the courses the student is enrolled in |

### Teacher

This entity represents a teacher who creates and manages courses. It has the following attributes:

| Name | Description |
| -- | -- |
| Id | A unique identifier for the teacher |
| User | A reference to the User entity representing the teacher's account |
| Courses | A collection of Course entities representing the courses the teacher has created and manages |

### Course

This entity represents a course offered by the system. It has the following attributes:

| Name | Description |
| -- | -- |
| Id|  A unique identifier for the course| 
| Name|  The name of the course| 
| Description|  A description of the course| 
| Status|  The status of the course, which can be either Public or Protected| 
| Teacher|  A reference to the Teacher entity who created and manages the course| 
| Students|  A collection of Student entities representing the students enrolled in the course| 
| Content|  A collection of CourseContent value objects representing the content of the course| 

### Learning Resource

This entity represents a learning resource such as a video, document, or image. It has the following attributes:

| Name | Description |
| -- | -- |
|Id| A unique identifier for the learning resource|
|Name| The name of the learning resource|
|Type| The type of the learning resource (video, document, image)|
|Course| A reference to the Course entity the learning resource is associated with|
|Visibility| The visibility of the learning resource, which can be either Public or Private|


### Quiz
This entity represents a quiz associated with a course. It has the following attributes:

| Name | Description |
| -- | -- |
|Id| A unique identifier for the quiz|
|Name| The name of the quiz|
|Course| A reference to the Course entity the quiz is associated with|
|Questions| A collection of Question value objects representing the questions in the quiz|

### Assignment

This entity represents an assignment associated with a course. It has the following attributes:

| Name | Description |
| -- | -- |
|Id| A unique identifier for the assignment|
|Name| The name of the assignment|
|Course| A reference to the Course entity the assignment is associated with|
|Description| A description of the assignment|
|Deadline| The deadline for submitting the assignment|

### Comment

This entity represents a comment posted by a user on a piece of content in a course. It has the following attributes:

| Name | Description |
| -- | -- |
|Id| A unique identifier for the comment|
|Content| The content of the comment|
|User| A reference to the User entity representing the user who posted the comment|
|Course| A reference to the Course entity representing the course the comment is associated with|

### Grade

This entity represents a grade assigned to a student for an assignment or quiz. It has the following attributes:

| Name | Description |
| -- | -- |
|Id| A unique identifier for the grade|
|Score| The score assigned to the student|
|Assignment| A reference to the Assignment entity the grade is associated with|
|Quiz| A reference to the Quiz entity the grade is associated with|
|Student| A reference to the Student entity representing the student who|

## Value Objects

### CourseContent

| Name | Description |
| -- | -- |
|Videos| list of video URLs|
|Documents| list of document URLs|
|Images| list of image URLs|

### CourseStatus

| Name | Description |
| -- | -- |
|Open| boolean value|
|Closed| boolean value|
|InProgress|boolean value|

### ContentVisibility

| Name | Description |
| -- | -- |
|Public| boolean value|
|Protected| boolean value|

### NotificationType

| Name | Description |
| -- | -- |
|Email| string value|
|ChatMessage| string value|

## Aggregates

* **UserAggregate**
Manages the creation, updating, and deletion of users

```
UserAggregate
├─ User
│  ├─ id: UserId
│  ├─ email: string
│  ├─ password: string
│  └─ roles: List[Role]
├─ Student
│  ├─ id: StudentId
│  └─ user_id: UserId
└─ Teacher
   ├─ id: TeacherId
   └─ user_id: UserId
```

* **CourseAggregate**
Manages the creation, updating, and deletion of courses

```
CourseAggregate
├─ Course
│  ├─ id: CourseId
│  ├─ name: string
│  ├─ description: string
│  ├─ status: CourseStatus
│  └─ teacher: Teacher
├─ LearningResource
│  ├─ id: LearningResourceId
│  ├─ name: string
│  ├─ type: ResourceType
│  ├─ visibility: ContentVisibility
│  ├─ content: string
│  └─ course_id: CourseId
├─ Quiz
│  ├─ id: QuizId
│  ├─ name: string
│  ├─ description: string
│  ├─ questions: List[Question]
│  ├─ visibility: ContentVisibility
│  └─ course_id: CourseId
├─ Assignment
│  ├─ id: AssignmentId
│  ├─ name: string
│  ├─ description: string
│  ├─ file: File
│  ├─ visibility: ContentVisibility
│  └─ course_id: CourseId
├─ Comment
│  ├─ id: CommentId
│  ├─ content: string
│  ├─ user_id: UserId
│  ├─ course_id: CourseId
│  └─ timestamp: datetime
└─ Grade
   ├─ id: GradeId
   ├─ score: int
   ├─ user_id: UserId
   ├─ course_id: CourseId
   └─ timestamp: datetime

```
* **NotificationAggregate**
Manages the creation and delivery of notifications

```
NotificationAggregate
├─ NotificationType
│  ├─ id: NotificationTypeId
│  └─ name: string
└─ Notification
   ├─ id: NotificationId
   ├─ type_id: NotificationTypeId
   ├─ sender_id: UserId
   ├─ recipient_id: UserId
   ├─ content: string
   └─ timestamp: datetime

```

## Repositories

### UserRepository
- The UserRepository is responsible for managing the persistence of User entities.
- It provides the necessary methods for querying and storing User entities, such as:


| Name | Description |
| -- | -- |
| findById(userId: string): Promise<User \| null> | find a User entity by its ID |
| findByEmail(email: string): Promise<User \| null> | find a User entity by its email address |
| save(user: User): Promise<void> | save a User entity to the database |
| delete(user: User): Promise<void> | delete a User entity from the database |

### CourseRepository
- The CourseRepository is responsible for managing the persistence of Course entities.
- It provides the necessary methods for querying and storing Course entities, such as

| Name | Description |
| -- | -- |
|findById(courseId: string): Promise<Course \| null> | find a Course entity by its ID|
|findAll(): Promise<Course[]> | retrieve all Course entities|
|findByTeacherId(teacherId: string): Promise<Course[]> | find all Course entities taught by a specific Teacher|
|findByStudentId(studentId: string): Promise<Course[]> | find all Course entities subscribed to by a specific Student|
|save(course: Course): Promise<void> | save a Course entity to the database|
|delete(course: Course): Promise<void> | delete a Course entity from the database|

## Services

* **UserManagementService**
Manages user-related functionality such as creating, updating, and deleting users
* **CourseManagementService**
Manages course-related functionality such as creating, updating, and deleting courses, assigning courses to students, and approving students for protected courses
* **LearningResourceService**
Manages learning resource-related functionality such as uploading videos, documents, and images, assigning quizzes and assignments to courses, and changing content visibility
* **CommunicationService**
Manages communication-related functionality such as posting comments, messaging, and sending email notifications
* **AnalyticsService**
Manages analytics-related functionality such as tracking student progress and performance, generating reports, and analyzing data
* **GradingService**
Manages grading and assessment-related functionality such as grading assignments and assessments, providing feedback to students, and managing grades and transcripts