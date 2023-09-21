```
{
  session:{
     user: { },
   },

  relationships: {
     Clients [or Freelancers]: {
       id: {}
     },
     allFreelancers: {
        id: {}
     }
  },
  notes: {
     byClient: {
        clientId: [noteId, noteId]
     }
     all: {
        noteId: {note}
     }
    
  },
  task: {
     byClient: {
        clientId: [noteId, noteId]
     }
     all: {
        noteId: {note}
     }
  }
}

```