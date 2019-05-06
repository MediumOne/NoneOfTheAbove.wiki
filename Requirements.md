Note: I have written this document with a very basic understanding of server side system design. I might not have used common industry standard terms for common problems. I intend to use this exercise to learn the common problems and industry standard solutions.

### Functional

1. Create a quiz (by an admin)
2. Play a quiz (by users - upto 1000 per quiz)
3. Admin can retrieve quiz data later.
4. Users have login?

### Non-functional

1. All functionality exposed using REST APIs.
2. UI uses these REST APIs.
3. Can be deployed very easily during a Tech Fair or conference. May be using containers?
4. High-reliability when quiz is occurring. Even if one error occurs in the system for one user, then the entire quiz is jeopardized.