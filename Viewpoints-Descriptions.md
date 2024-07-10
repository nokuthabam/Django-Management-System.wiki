## Logical View

> ![Class Diagram](https://github.com/nokuthabam/Django-Management-System/assets/67168444/9276e321-bb69-47b3-9bef-7b1ebab5a977)

The class diagram above for a student management system, showing the relationships and attributes of different classes involved.
* Student is associated with Course.
* Instructor is associated with Course and Subject.
* Course has a one-to-many relationship with Subject.
* Subject has a many-to-one relationship with Course.
* Assignment is associated with Course.
* Grade is associated with both Student and Subject through the attributes student_id and subject_id.

## Scenarios
> ![Use Cases Diagram](https://github.com/nokuthabam/Django-Management-System/assets/67168444/4b1b29c1-024e-415c-b615-4b6102cb030a)
