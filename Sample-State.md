# Sample State

```javascript
{
  notes: {
    all : {
      '6279936bf422fe7e5b1abfb7' : {
        _id: "6279936bf422fe7e5b1abfb7",
        codebody: "const methodName = (args) => {\n  console.log(args[1])\n}"
        comments: ['f2f73426bf422fe7e5h1abab7'],
        createdAt: "2022-05-09T22:19:23.495Z",
        resources: [],
        tags: ['javascript', 'event listeners'],
        textdetails: "",
        title: "",
        updatedAt: "2022-05-09T22:19:23.495Z",
        user: "62798ffd9c2ad8be9eb9c988",
        __v: 0,
      },
    },
    user : [
      {
        _id: "6279936bf422fe7e5b1abfb7",
        codebody: "const methodName = (args) => {\n  console.log(args[1])\n}"
        comments: ['f2f73426bf422fe7e5h1abab7'],
        createdAt: "2022-05-09T22:19:23.495Z",
        resources: [],
        tags: ['javascript', 'event listeners'],
        textdetails: "",
        title: "",
        updatedAt: "2022-05-09T22:19:23.495Z",
        user: "62798ffd9c2ad8be9eb9c988",
        __v: 0,
      },
      ... // array with all of the current user's notes 
    ],
    new : {
        _id: "6279936bf422fe7e5b1abfb7",
        codebody: "const methodName = (args) => {\n  console.log(args[1])\n}"
        comments: [],
        createdAt: "2022-05-09T22:19:23.495Z",
        resources: [],
        tags: ['javascript', 'event listeners'],
        textdetails: "This is a great method to reference",
        title: "",
        updatedAt: "2022-05-09T22:19:23.495Z",
        user: "62798ffd9c2ad8be9eb9c988",
        __v: 0,
      },
  },
  comments : {
    'f2f73426bf422fe7e5h1abab7' : {
      _id : 'f2f73426bf422fe7e5h1abab7',
      noteId : '7879c58b3fc0fb3b179592e8',
      userId : '7c8z7ycastdasdjo89asdjix8',
      body : 'Great job on the composition!',
      createdAt : '2022-05-09T22:19:23.495Z'
    }
  },
  errors : {
    notes : ['Code note must be at least 5 characters long'],
    session : ['Passwords must match'],
  },
  session: { 
    isAuthenticated: true,
    isSignedIn: true,
    user: {
      exp: 1652233193
      iat: 1652229593
      id: "62798ffd9c2ad8be9eb9c988"
      username: "guest_user"
      }
  }
}
```