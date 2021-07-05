Here I outline the work for issues #542 through #545

- DB:
   - New table Class: `{owner: TEACHER_ID, id: ID, name: STRING, students: [ID, ...], created: DATE}`
   - New columns for User table: `class_member: [CLASSID, ...]` (for students), `class_owner: [CLASSID, ...]` (for teachers)

- Backend routes:
   - POST /class
   - GET /classes (returns all classes for the given teacher, including all fields)
   - PUT /class/ID (updates a class; available update fields: `name`)
   - DELETE /class/ID
   - GET /class/ID (includes student info)
   - DELETE /class/CLASSID/member/MEMBERID (for teacher to remove student from class)
   - POST /class/ID/join (for student who wants to join a class)

- UI: 
   - Teachers, top level view:
      - List all classes.
      - Create new class (provide optional name).
      - Edit class (name only).
      - Delete class.
   - Teachers, class view:
      - See table of students (username, last login, highest level, programs, latest shared program)
      - Remove student button
      - See invite link at bottom
   - Student landing page for joining class

- Additional work:
   - Rework client-side /signup & /login methods to join a class if the student enters Hedy through a class invite link
   - When a teacher is deleted (or when the user loses the teacher status), delete all their classes.
   - When a student is deleted, remove them from all classes.

Questions:
- Can we make the link to join a class be based on the id of the class? Or do we want links to be shorter or have other properties?
- The latest shared program of a student would be equivalent to the latest saved public program by the student?
- The highest level tracking can only currently be done by saved programs. Do we intend to track if students execute (but don't save) programs on higher levels? 
- Can students see which classes they are part of? 
- Can a student remove themselves from a class?