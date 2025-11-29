# Questions

### Question 1:- Find all the topics and tasks which are thought in the month of October

### Answer

I used to find method with **_(greater than or equal to '$gte')_** & **_(lesser than or equal to '$lte')_**

#### For Topics thought in the month od October

```sql
db.topics.find({"date": {$gte: ISODate("2020-10-01"), $lte: ISODate("2020-10-31")}})
```

#### output

```
{
  _id: ObjectId('6926d8dead97b91b839f082d'),
  name: 'HTML',
  date: 2020-10-15T00:00:00.000Z
}
{
  _id: ObjectId('6926d8dead97b91b839f082e'),
  name: 'CSS',
  date: 2020-10-16T00:00:00.000Z
}
{
  _id: ObjectId('6926d8dead97b91b839f082f'),
  name: 'JavaScript',
  date: 2020-10-17T00:00:00.000Z
}
{
  _id: ObjectId('6926d8dead97b91b839f0830'),
  name: 'Advanced JavaScript',
  date: 2020-10-20T00:00:00.000Z
}
```

#### For Tasks thought in the month od October

```sql
db.tasks.find({"date": {$gte: ISODate("2020-10-01"), $lte: ISODate("2020-10-31")}})
```

#### output

```
{
  _id: ObjectId('6926dae9ad97b91b839f0831'),
  topic_id: ObjectId('6926d8dead97b91b839f082d'),
  title: 'HTML Task',
  date: 2020-10-18T00:00:00.000Z,
  submitted_by: [
    ObjectId('6926d489ad97b91b839f080f'),
    ObjectId('6926d489ad97b91b839f0810'),
    ObjectId('6926d489ad97b91b839f0811'),
    ObjectId('6926d4d4ad97b91b839f0814')
  ]
}
{
  _id: ObjectId('6926dae9ad97b91b839f0832'),
  topic_id: ObjectId('6926d8dead97b91b839f082e'),
  title: 'CSS Task',
  date: 2020-10-18T00:00:00.000Z,
  submitted_by: [
    ObjectId('6926d489ad97b91b839f080f'),
    ObjectId('6926d4d4ad97b91b839f0813'),
    ObjectId('6926d489ad97b91b839f0812'),
    ObjectId('6926d4d4ad97b91b839f0811')
  ]
}
{
  _id: ObjectId('6926dae9ad97b91b839f0833'),
  topic_id: ObjectId('6926d8dead97b91b839f082f'),
  title: 'JavaScript Task',
  date: 2020-10-19T00:00:00.000Z,
  submitted_by: [
    ObjectId('6926d489ad97b91b839f080f'),
    ObjectId('6926d489ad97b91b839f0810'),
    ObjectId('6926d489ad97b91b839f0811')
  ]
}
{
  _id: ObjectId('6926dae9ad97b91b839f0834'),
  topic_id: ObjectId('6926d8dead97b91b839f0830'),
  title: 'Advanced JavaScript Task',
  date: 2020-10-22T00:00:00.000Z,
  submitted_by: [
    ObjectId('6926d489ad97b91b839f080f'),
    ObjectId('6926d4d4ad97b91b839f0814')
  ]
}
```

---

### Question 2:- Find all the company drives which appeared between 15 oct-2020 and 31-oct-2020

### Answer

I used to find method with **_(greater than or equal to '$gte')_** & **_(lesser than or equal to '$lte')_**

```sql
db.companies.find({"date": {$gte: ISODate("2020-10-15"), $lte: ISODate("2020-10-31")}})
```

#### output

```
{
  _id: ObjectId('6926dbf0ad97b91b839f0835'),
  name: 'Google',
  date: 2020-10-15T00:00:00.000Z,
  attend_persons: [
    ObjectId('6926d489ad97b91b839f080f'),
    ObjectId('6926d4d4ad97b91b839f0814')
  ]
}
{
  _id: ObjectId('6926dbf0ad97b91b839f0836'),
  name: 'Zoho',
  date: 2020-10-16T00:00:00.000Z,
  attend_persons: [
    ObjectId('6926d489ad97b91b839f0810'),
    ObjectId('6926d489ad97b91b839f0811')
  ]
}
{
  _id: ObjectId('6926dbf0ad97b91b839f0837'),
  name: 'Meta',
  date: 2020-10-16T00:00:00.000Z,
  attend_persons: [
    ObjectId('6926d489ad97b91b839f0812'),
    ObjectId('6926d489ad97b91b839f0813')
  ]
}
```

---

### Question 3:- Find all the company drives and students who are appeared for the placement.

### Answer

Here I use _aggregate_ function used to perform operations like filter, group by, join, sorting.

**_lookup_** - It used to perform join operation on user and companies and matching **_attend_persons_** ids with user ids and students_presented will have all students details.

```sql
db.companies.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "attend_persons",
      foreignField: "_id",
      as: "students_presented"
    }
  }
])

```

#### output

```
{
  _id: ObjectId('6926dbf0ad97b91b839f0835'),
  name: 'Google',
  date: 2020-10-15T00:00:00.000Z,
  attend_persons: [
    ObjectId('6926d489ad97b91b839f080f'),
    ObjectId('6926d4d4ad97b91b839f0814')
  ],
  students_presented: [
    {
      _id: ObjectId('6926d489ad97b91b839f080f'),
      name: 'Leoalex',
      email: 'leoalex@gmail.com',
      mentor_id: ObjectId('6926d3a9ad97b91b839f080c'),
      codekata_score: 75
    },
    {
      _id: ObjectId('6926d4d4ad97b91b839f0814'),
      name: 'kishore',
      email: 'kishore@gmail.com',
      mentor_id: ObjectId('6926d3a9ad97b91b839f080c'),
      codekata_score: 100
    }
  ]
}
{
  _id: ObjectId('6926dbf0ad97b91b839f0836'),
  name: 'Zoho',
  date: 2020-10-16T00:00:00.000Z,
  attend_persons: [
    ObjectId('6926d489ad97b91b839f0810'),
    ObjectId('6926d489ad97b91b839f0811')
  ],
  students_presented: [
    {
      _id: ObjectId('6926d489ad97b91b839f0810'),
      name: 'Sathya',
      email: 'sathya@gmail.com',
      mentor_id: ObjectId('6926d3a9ad97b91b839f080d'),
      codekata_score: 85
    },
    {
      _id: ObjectId('6926d489ad97b91b839f0811'),
      name: 'Deepak',
      email: 'deepak@gmail.com',
      mentor_id: ObjectId('6926d3a9ad97b91b839f080d'),
      codekata_score: 50
    }
  ]
}
{
  _id: ObjectId('6926dbf0ad97b91b839f0837'),
  name: 'Meta',
  date: 2020-10-16T00:00:00.000Z,
  attend_persons: [
    ObjectId('6926d489ad97b91b839f0812'),
    ObjectId('6926d489ad97b91b839f0813')
  ],
  students_presented: [
    {
      _id: ObjectId('6926d489ad97b91b839f0812'),
      name: 'Santhosh',
      codekata_score: 65,
      email: 'santhosh@gmail.com',
      mentor_id: ObjectId('6926d3a9ad97b91b839f080c')
    }
  ]
}
```

---

### Question 4:- Find the number of problems solved by the user in codekata.

### Answer

Here I use _aggregate_ function used to perform operations like filter, group by, join, sorting.

**$lookup** - It used to perform join operation on user and codekata and matching **user_id** with user id.

**$project** - It used to show / format the output of the query. Here I used to show user name and problems solved by that user.

```sql
db.codekata.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "user_info"
    }
  },
  {
    $project: {
      _id: 0,
      userName: { $arrayElemAt: [ "$user_info.name", 0] },
      solved: 1,
    }
  }
])
```

#### output

```
{
  solved: 200,
  userName: 'Leoalex'
}
{
  solved: 150,
  userName: 'Sathya'
}
{
  solved: 250,
  userName: 'Deepak'
}
{
  solved: 275,
  userName: 'Santhosh'
}
{
  solved: 300,
  userName: 'Harish'
}
{
  solved: 350,
  userName: 'kishore'
}
```

---

### Question 5:- Find all the mentors with who has the mentee's count more than 15

### Answer

I didn't add any field like mentee_count to mentors collection. So, now I'm adding here for all three mentors I have.

Adding mentee_count to mentors collection.

##### Mentor 1:

```sql
db.mentors.updateOne({_id: ObjectId('6926d3a9ad97b91b839f080c')}, {$set: {"mentee_count": 20}})
```

output

```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

##### Mentor 2:

```sql
db.mentors.updateOne({_id: ObjectId('6926d3a9ad97b91b839f080d')}, {$set: {"mentee_count": 10}})
```

output

```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

##### Mentor 3:

```sql
db.mentors.updateOne({_id: ObjectId('6926d3a9ad97b91b839f080e')}, {$set: {"mentee_count": 15}})
```

output

```
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}
```

Here is the query for finding the mentor who have more than 15 mentee_count.

```sql
db.mentors.find({ "mentee_count": { $gt: 15 } })
```

#### output

```
{
  _id: ObjectId('6926d3a9ad97b91b839f080c'),
  name: 'Rupan',
  email: 'rupan@gmail.com',
  mentee_count: 20
}
```

---

### Question 6:- Find the number of users who are absent and task is not submitted between 15 oct-2020 and 31-oct-2020

### Answer

#### For getting Absent user between 15 oct-2020 and 31-oct-2020

Here I use aggregate to get absent user info.

**_match_** - It's used to get data by given info. [here I used to get attendance data which status is *absent* and in date range from *15-10-2020* to *31-10-2020*].

**_$lookup_** - It used to join users collection to attendance collection from result of match operation. and named as _"absent_users"_.

NOTE: 2nd match operation is used to removed the absent data where user info is empty.

**_project_** - It used to format data to show in output. [Here I used to show only user name and attendance status].

```sql
db.attendance.aggregate([
  {
    $match: {
      "date": { $gte: ISODate("2020-10-15"), $lte: ISODate("2020-10-31")},
      "status": {$eq: "absent"}
    },
  },
  {
    $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "absent_users"
    },
  },
  {
    $match: {
     "absent_users":{
       $ne: []
     }
    }
  },
  {
    $project: {
      _id: 0,
      userName: { $arrayElemAt: [ "$absent_users.name", 0] },
      status: 1,
    }
  }
])
```

#### output

```
{
  status: 'absent',
  userName: 'Sathya'
}
{
  status: 'absent',
  userName: 'Leoalex'
}
{
  status: 'absent',
  userName: 'Santhosh'
}
{
  status: 'absent',
  userName: 'Sathya'
}
{
  status: 'absent',
  userName: 'Deepak'
}
```

#### For users who are not submitted the task between 15 oct-2020 and 31-oct-2020

Here I use aggregate to get user info who are not submitted the task within the date range from _15-10-2020_ to _31-10-2020_.

**_match_** - It's used to get data within given date range.

**_unwind_** - It's used to get separate document for elements in an array.

**_group_** - It's used to group the data. [here I used to create a group for submitted users]

**_lookup_** - It used to join users collection to tasks collection from result of group operation. and named as _"not_submitted_users"_.

**_project_** - It used to format data to show in output. [Here I used to show only user name and user email].

```sql
db.tasks.aggregate([
  {
    $match: {
      "date": {
        $gte: ISODate("2020-10-15"),
        $lte: ISODate("2020-10-31")
      }
    }
  },
  {
    $project: { submitted_by: 1 }
  },
  {
    $unwind: "$submitted_by"
  },
  {
    $group: {
      _id: null,
      submitted_users: { $addToSet: "$submitter_by" }
    }
  },
  {
    $lookup: {
      from: "users",
      let: { submittedUsers: "$submitted_users" },
      pipeline: [
        {
          $match: {
            $expr: {
              $not: [
                {
                  $in: ["_id", "$$submittedUsers"]
                }
              ]
            }
          }
        },
        {
          $project: {
            _id: 0,
            name: 1,
            email: 1
          }
        }
      ],
      as: "not_submitted_users"
    }
  },
  { $unwind: "$not_submitted_users" },
  {
    $project: {
      _id: 0,
      name: "$not_submitted_users.name",
      email: "$not_submitted_users.email"
    }
  }
])

```

#### output

```
{
  name: 'Leoalex',
  email: 'leoalex@gmail.com'
}
{
  name: 'Sathya',
  email: 'sathya@gmail.com'
}
{
  name: 'Deepak',
  email: 'deepak@gmail.com'
}
{
  name: 'Santhosh',
  email: 'santhosh@gmail.com'
}
{
  name: 'Harish',
  email: 'harish@gmail.com'
}
{
  name: 'kishore',
  email: 'kishore@gmail.com'
}
```
