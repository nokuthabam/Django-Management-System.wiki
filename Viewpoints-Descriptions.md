## Logical View

> ![Class Diagram drawio](https://github.com/user-attachments/assets/412a6f4b-cf2c-4b66-8d82-056c66e9cbf8)

#### Entities Represented
* Course: Represents an academic course offered within the system, identified uniquely by its id. Each course has a name and a description.
* Subject: Represents a specific subject within a course. Each subject is linked to a Course through a foreign key relationship (course_id). Subjects are identified by their id and have a name.
* AdminUser, Instructor, Student: These models represent different types of users within the system.
* AdminUser: Users with administrative privileges, associated with a standard Django User object and identified by a user_type.
* Instructor: Users who belong to a particular course department and teach subjects (Subject). Each instructor is associated with a specific Course and Subject.
* Student: Users enrolled in courses (Course) and subjects (Subject). Each student is associated with a specific Course and can enroll in multiple subjects (ManyToMany relationship with Subject).

#### Relationships
* Instructor and Subject: An Instructor can teach a single subject, and each Subject can have a single Instructor. This relationship supports the teaching assignments within different subjects across courses.
* Assignment and Subject: Assignments are specific tasks or assessments associated with a Subject. Each Assignment belongs to one Subject, allowing instructors to manage tasks within their assigned subjects.
* Grade and Assignment: Grades represent the assessment results given to Students for Assignments within specific Subjects. Each Grade is tied to one Student, one Subject, and one Assignment, providing a detailed record of student performance.
* Course and Student: Many students can enrol in a course, each student can only enrol in one course at a time.
* Course and Subject: Each subject only belongs to one course. A course may have many subjects.
* Subject and Student: Each student may enrol in a subject once. A subject can have multiple students.

#### Logical Integrity
* The model ensures logical integrity through foreign key relationships (ForeignKey) and many-to-many (ManyToMany) relationships, ensuring that each entity (Course, Subject, User types) maintains its associations and properties consistently.
* Attributes such as user_type and standard fields from Django's User model (username, email, etc.) ensure that user management aligns with typical authentication and authorization processes.

* This logical view provides a foundation for managing educational courses, subjects, assignments, and grading within an administrative framework. It supports multiple user roles with distinct capabilities, ensuring that administrative tasks, instructional activities, and student management are efficiently handled within the system.
* The design allows for scalability by accommodating multiple courses, subjects, and users. It supports future enhancements such as additional user roles, more complex assignment structures, or expanded grading criteria without compromising the logical structure or data integrity.

## Scenarios
> ![Use Cases Diagram](https://github.com/nokuthabam/Django-Management-System/assets/67168444/4b1b29c1-024e-415c-b615-4b6102cb030a)
