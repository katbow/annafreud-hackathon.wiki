```
const clients = [ // array of objects

  {
    id: 1, // int
    firstName: 'Sarah', // string
    lastName: 'Jones', // string
    mobileNumber: '0750751234', // string
    assessmentCompleted: true // boolean,
    clinician: {
      name: 'Dr. Rudolph Krantz', // string
      number: '07865342478' //string
    },
    letters: [ // array of objects
      {
        id: 7, // int,
        status: 1, // int ( 1 -> 4 )
        stakeholder: { // obj
          id: 9, // int
          name: 'St. Widget\'s College' // string
          relationship: 'School' // string
        }
      },
      {
        ...
      }
    ]
  },
  {
    ...
  }

]
```