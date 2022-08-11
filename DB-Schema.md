### user.schema
```js
User {
  userName: string;
  email: string;
  address: string;
  gender: string;
  age: number;
  answers: [
    {
      type: mongoose.Schema.Types.ObjectId;
      ref: 'Answer';
    },
  ];
  issues: [
    {
      type: mongoose.Schema.Types.ObjectId;
      ref: 'Issue';
    },
  ];
}
```
---
### issue.schema
```js
Issue {
  title: string;
  answerTextO: string;
  answerTextX: string;
  answerTextS: string;
  answers: [
    {
      type: mongoose.Schema.Types.ObjectId;
      ref: 'Answer';
    },
  ];
  user: {
    type: mongoose.Schema.Types.ObjectId;
    ref: 'User';
  };
}
```
---
### answer.schema
```js
Answer {
  answer: string;
  user: {
    type: mongoose.Schema.Types.ObjectId;
    ref: 'User';
  };
  issue: {
    type: mongoose.Schema.Types.ObjectId;
    ref: 'Issue';
  };
}
```
---
### stats.schema
```js
Stats {
  issueId: mongoose.Schema.Types.ObjectId;
  mapName: string;
  regionName: string;
  count: number;
  male: {
    count: number;
    yes: number;
    no: number;
    so: number;
    age: {
      '10대': number;
      '20대': number;
      '30대': number;
      '40대': number;
      '50대': number;
      '60대이상': number;
    };
  };
  female: {
    count: number;
    yes: number;
    no: number;
    so: number;
    age: {
      '10대': number;
      '20대': number;
      '30대': number;
      '40대': number;
      '50대': number;
      '60대이상': number;
    };
  };
}
```
