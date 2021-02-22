{ user: {
    firstName: string,
    email: string,
    password: string,
   goalIds: array
  },
   goals: [
        {  GoalID: integer,
           body: string, 
           title: string,
           createdAt: timeStamp,
           expirationDate: timeStamp, {null, ok}
           avatar: base64,
           checkInterval: integer 
        }        
   ],
   journals: {
      createdAt: dateTime,
      expiration: dateTime, 
      successFailure: boolean,
      body: textarea,
      noteToSelf: textarea,
      linkedMedia: array
      goalId:  
    }
}



}