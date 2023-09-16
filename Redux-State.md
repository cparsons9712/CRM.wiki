```
{
  session:{
     user: { },
   },

  // if the current signed-in user is a freelancer
  dashboard: {
    tasks: {
      all: {id: { }},
      low: {id: { }},
      med: {id:{ }},
      high: {id:{ }},
    },
    appointments: {id: {}},
    messages: {id:{}},
  },
  clients: {
    id: {
      userInfo: { },
      tasks: {
        all: {id: {}},
        low: {id: {}},
        med: {id: {}},
        high: {id: {}},
      },
      messages: {id: {}},
      appointments: {id: {}},
      notes: {id: {}},
    },
  },
  currentClientId: id,

// if the current user is a client ::: 

  dashboard: {
     messages: {id: {}}
     appointments: {id: {}}
     myFreelancers: {id: {userInfo}}
  }
  freelancers: {
     id: {
        userInfo: { },
        reviews: {id: {}},
        messages: {id: {}},
        appointments: {id: {}},
        availability: {id: {}},
        services: {id: {}}
   },
 },
  currentFreelancerId: id,
}

```