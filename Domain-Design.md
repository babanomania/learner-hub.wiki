* User
> - id
> - User Name
> - User Type (student,instructor)
> - User Email
> - User Mobile

* Course
> - id
> - Course Name
> - plan
> - created_by

* Course Plan
> - id
> - course_id
> - item_type (Resource,Quiz,Assessment)

* Resource
> - id
> - Resource Name
> - Resource Type (document,video,image)
> - relative_path
> - uploaded_by
> - permission type (public,private)

* Quiz
> - id
> - Name
> - [entries]

* Quiz Entry
> - id
> - question
> - option1
> - option2
> - option3
> - option4
> - Answer Id

* Assessment
> - id
> - content