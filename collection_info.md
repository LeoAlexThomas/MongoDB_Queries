# Queries to create setup

### Creating database

```sql
use classProgram
switched to db classProgram
```

### Creating mentor collection in created database

```sql
db.mentors.insertMany([
  {
    name: "Rupan",
    email: "rupan@gmail.com"
  },
  {
    name: "Deepan",
    email: "deepan@gmail.com"
  },
  {
    name: "Manoj",
    email: "manoj@gmail.com"
  }
])
```

#### Output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926d3a9ad97b91b839f080c'),
    '1': ObjectId('6926d3a9ad97b91b839f080d'),
    '2': ObjectId('6926d3a9ad97b91b839f080e')
  }
}
```

---

### Creating user collection in database

```sql
db.users.insertMany([
  {
    name: "Leoalex",
    email: "leoalex@gmail.com",
    mentor_id: ObjectId('6926d3a9ad97b91b839f080c'),
    codekata_score: 75
  },
  {
    name: "Sathya",
    email: "sathya@gmail.com",
    mentor_id: ObjectId('6926d3a9ad97b91b839f080d'),
    codekata_score: 85
  },
  {
    name: "Deepak",
    email: "deepak@gmail.com",
    mentor_id: ObjectId('6926d3a9ad97b91b839f080d'),
    codekata_score: 50
  },
  {
    name: "Santhosh",
    email: "santhosh@gmail.com",
    mentor_id: ObjectId('6926d3a9ad97b91b839f080c'),
    codekata_score: 65
  },
  {
    name: "Harish",
    email: "harish@gmail.com",
    mentor_id: ObjectId('6926d3a9ad97b91b839f080e'),
    codekata_score: 95
  },
  {
    name: "kishore",
    email: "kishore@gmail.com",
    mentor_id: ObjectId('6926d3a9ad97b91b839f080c'),
    codekata_score: 100
  }
])
```

#### output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926d489ad97b91b839f080f'),
    '1': ObjectId('6926d489ad97b91b839f0810'),
    '2': ObjectId('6926d489ad97b91b839f0811'),
    '3': ObjectId('6926d489ad97b91b839f0812'),
    '4': ObjectId('6926d4d4ad97b91b839f0813'),
    '5': ObjectId('6926d4d4ad97b91b839f0814')
  }
}
```

---

### Creating attendance collection

#### Attendance for 15-10-2020

```sql
db.attendance.insertMany(
  [
    {
      user_id: ObjectId('6926d489ad97b91b839f080f'),
      date: ISODate("2020-10-15"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0810'),
      date: ISODate("2020-10-15"),
      status: "absent",
    },
    {
      user_id:  ObjectId('6926d489ad97b91b839f0811'),
      date: ISODate("2020-10-15"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0812'),
      date: ISODate("2020-10-15"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0813'),
      date: ISODate("2020-10-15"),
      status: "absent",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0814'),
      date: ISODate("2020-10-15"),
      status: "present",
    },
  ]
)
```

#### output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926d78fad97b91b839f0815'),
    '1': ObjectId('6926d78fad97b91b839f0816'),
    '2': ObjectId('6926d78fad97b91b839f0817'),
    '3': ObjectId('6926d78fad97b91b839f0818'),
    '4': ObjectId('6926d78fad97b91b839f0819'),
    '5': ObjectId('6926d78fad97b91b839f081a')
  }
}
```

#### Attendance for 16-10-2020

```sql
db.attendance.insertMany(
  [
    {
      user_id: ObjectId('6926d489ad97b91b839f080f'),
      date: ISODate("2020-10-16"),
      status: "absent",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0810'),
      date: ISODate("2020-10-16"),
      status: "present",
    },
    {
      user_id:  ObjectId('6926d489ad97b91b839f0811'),
      date: ISODate("2020-10-16"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0812'),
      date: ISODate("2020-10-16"),
      status: "absent",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0813'),
      date: ISODate("2020-10-16"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0814'),
      date: ISODate("2020-10-16"),
      status: "absent",
    },
  ]
)
```

#### output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926d7baad97b91b839f081b'),
    '1': ObjectId('6926d7baad97b91b839f081c'),
    '2': ObjectId('6926d7baad97b91b839f081d'),
    '3': ObjectId('6926d7baad97b91b839f081e'),
    '4': ObjectId('6926d7baad97b91b839f081f'),
    '5': ObjectId('6926d7baad97b91b839f0820')
  }
}
```

#### Attendance for 17-10-2020

```sql
db.attendance.insertMany(
  [
    {
      user_id: ObjectId('6926d489ad97b91b839f080f'),
      date: ISODate("2020-10-17"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0810'),
      date: ISODate("2020-10-17"),
      status: "absent",
    },
    {
      user_id:  ObjectId('6926d489ad97b91b839f0811'),
      date: ISODate("2020-10-17"),
      status: "absent",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0812'),
      date: ISODate("2020-10-17"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0813'),
      date: ISODate("2020-10-17"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0814'),
      date: ISODate("2020-10-17"),
      status: "present",
    },
  ]
)
```

#### output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926d7e4ad97b91b839f0821'),
    '1': ObjectId('6926d7e4ad97b91b839f0822'),
    '2': ObjectId('6926d7e4ad97b91b839f0823'),
    '3': ObjectId('6926d7e4ad97b91b839f0824'),
    '4': ObjectId('6926d7e4ad97b91b839f0825'),
    '5': ObjectId('6926d7e4ad97b91b839f0826')
  }
}
```

#### Attendance for 20-10-2020

```sql
db.attendance.insertMany(
  [
    {
      user_id: ObjectId('6926d489ad97b91b839f080f'),
      date: ISODate("2020-10-20"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0810'),
      date: ISODate("2020-10-20"),
      status: "present",
    },
    {
      user_id:  ObjectId('6926d489ad97b91b839f0811'),
      date: ISODate("2020-10-20"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0812'),
      date: ISODate("2020-10-20"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0813'),
      date: ISODate("2020-10-20"),
      status: "present",
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0814'),
      date: ISODate("2020-10-20"),
      status: "present",
    },
  ]
)
```

#### output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926d80dad97b91b839f0827'),
    '1': ObjectId('6926d80dad97b91b839f0828'),
    '2': ObjectId('6926d80dad97b91b839f0829'),
    '3': ObjectId('6926d80dad97b91b839f082a'),
    '4': ObjectId('6926d80dad97b91b839f082b'),
    '5': ObjectId('6926d80dad97b91b839f082c')
  }
}
```

---

### Creating Topics collection

```sql
db.topics.insertMany([
  {
    name: "HTML",
    date: ISODate("2020-10-15")
  },
  {
    name: "CSS",
    date: ISODate("2020-10-16")
  },
  {
    name: "JavaScript",
    date: ISODate("2020-10-17")
  },
  {
    name: "Advanced JavaScript",
    date: ISODate("2020-10-20")
  }
])
```

#### output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926d8dead97b91b839f082d'),
    '1': ObjectId('6926d8dead97b91b839f082e'),
    '2': ObjectId('6926d8dead97b91b839f082f'),
    '3': ObjectId('6926d8dead97b91b839f0830')
  }
}
```

---

### Creating Tasks collection

```sql
db.tasks.insertMany(
  [
    {
      topic_id: ObjectId('6926d8dead97b91b839f082d'),
      title: "HTML Task",
      date: ISODate("2020-10-18"),
      submitted_by: [ObjectId('6926d489ad97b91b839f080f'), ObjectId('6926d489ad97b91b839f0810'),ObjectId('6926d489ad97b91b839f0811'),ObjectId('6926d4d4ad97b91b839f0814'),],
    },
      {

      topic_id: ObjectId('6926d8dead97b91b839f082e'),

      title: "CSS Task",

      date: ISODate("2020-10-18"),

      submitted_by: [ObjectId('6926d489ad97b91b839f080f'), ObjectId('6926d4d4ad97b91b839f0813'),ObjectId('6926d489ad97b91b839f0812'),ObjectId('6926d4d4ad97b91b839f0811'),],

    },

    {

      topic_id: ObjectId('6926d8dead97b91b839f082f'),

      title: "JavaScript Task",

      date: ISODate("2020-10-19"),

      submitted_by: [ObjectId('6926d489ad97b91b839f080f'), ObjectId('6926d489ad97b91b839f0810'),ObjectId('6926d489ad97b91b839f0811'),],

    },
    {

      topic_id: ObjectId('6926d8dead97b91b839f0830'),

      title: "Advanced JavaScript Task",

      date: ISODate("2020-10-22"),

      submitted_by: [ObjectId('6926d489ad97b91b839f080f'), ObjectId('6926d4d4ad97b91b839f0814'),],

    },
  ]
)
```

#### output

```
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926dae9ad97b91b839f0831'),
    '1': ObjectId('6926dae9ad97b91b839f0832'),
    '2': ObjectId('6926dae9ad97b91b839f0833'),
    '3': ObjectId('6926dae9ad97b91b839f0834')
  }
}
```

---

### Creating company drives collection

```sql
db.companies.insertMany(
  [
    {
      name: "Google",
      date: ISODate("2020-10-15"),
      attend_persons: [ObjectId('6926d489ad97b91b839f080f'), ObjectId('6926d4d4ad97b91b839f0814'),]
    },
     {
      name: "Zoho",
      date: ISODate("2020-10-16"),
      attend_persons: [ObjectId('6926d489ad97b91b839f0810'),ObjectId('6926d489ad97b91b839f0811'),]
    },
    {
      name: "Meta",
      date: ISODate("2020-10-16"),
      attend_persons: [ObjectId('6926d489ad97b91b839f0812'),ObjectId('6926d489ad97b91b839f0813'),]
    },
  ]
)
```

#### output

```output
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926dbf0ad97b91b839f0835'),
    '1': ObjectId('6926dbf0ad97b91b839f0836'),
    '2': ObjectId('6926dbf0ad97b91b839f0837')
  }
}
```

---

### Creating Codekata collection

```sql
db.codekata.insertMany(
  [
    {
      user_id: ObjectId('6926d489ad97b91b839f080f'),
      date: ISODate("2020-10-23"),
      solved: 200
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0810'),
      date: ISODate("2020-10-24"),
      solved: 150
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0811'),
      date: ISODate("2020-10-25"),
      solved: 250
    },
    {
      user_id: ObjectId('6926d489ad97b91b839f0812'),
      date: ISODate("2020-10-26"),
      solved: 275
    },
    {
      user_id: ObjectId('6926d4d4ad97b91b839f0813'),
      date: ISODate("2020-10-27"),
      solved: 300
    },
    {
      user_id: ObjectId('6926d4d4ad97b91b839f0814'),
      date: ISODate("2020-10-25"),
      solved: 350
    },
  ]
)
```

#### output

```output
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6926dcd1ad97b91b839f0838'),
    '1': ObjectId('6926dcd1ad97b91b839f0839'),
    '2': ObjectId('6926dcd1ad97b91b839f083a'),
    '3': ObjectId('6926dcd1ad97b91b839f083b'),
    '4': ObjectId('6926dcd1ad97b91b839f083c'),
    '5': ObjectId('6926dcd1ad97b91b839f083d')
  }
}
```
