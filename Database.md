
## Feeding the local database

Hedy uses a local database in developing environments. This database is called `dev_database.py` and it's not tracked by Git. To feed this local database you can use the one that's been filled with data already, `data-for-testing.json`, it contains:

1. Five users, from user1 to user5.
2. One teacher called teacher1.
3. Five students, from student1 to student5.
4. A class called CLASS1.
5. Several saved programs, quiz attempt and some users have achievements.

The password to all of the accounts is 123456

To feed the dev database with the data in this one, you can run:

```bash
bash feed_dev_database.sh
```