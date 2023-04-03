``` js

{ 
  entities: {
          users: {
               1: {
                id: 1,
                username: "Fred Johnson",
                email: "spaceman@pirate.com",
                }, 
               2: {
                id: 2,
                username: "Captain Hook",
                email: "regularJ0e@pirate.com",
                listings: [4, 12]
                },
               3: {
                id: 4,
                username: "Han Solo",
                email: "flyinSol0@spacepirate.com",
                listings: [2]
                }
          }, 
        listings: {
                2: {
                 id: 2,
                 listerId: 4,
                 price: 17_000,
                 type: "sale",
                 location: "20000.2022, 11313.099, 0.551",
                 capactity: 4
                  },
                4: {
                 id: 4,
                 listerId: 2,
                 price: 500,
                 type: "rent",
                 location: "74.00040, -91.0330",
                 capacity: "30"
               }
          },
       favorites: {
                1: {
                 id: 1,
                 userId: 1,
                 listingId: 4
                 },
                2: {
                 id: 2,
                 userId: 3,
                 listingId: 12
                 }
          },
             ui: {
               modal: true/false,
          },
         errors: {
               loginForm: ["Incorrect Credentials"],
               listingForm: ["Missing required fields"]
          },
        session: { 
               currentUserId: 404
          }
  }
}


```