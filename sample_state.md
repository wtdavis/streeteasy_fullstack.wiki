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
                 lister_id: 4,
                 price: 17_000,
                 type: "sale",
                 location: "20000.2022, 11313.099, 0.551",
                 capactity: 4
                  },
                4: {
                 id: 4,
                 lister_id: 2,
                 price: 500,
                 type: "rent",
                 location: "74.00040, -91.0330",
                 capacity: "30"
               }
          },
       favorites: {
                1: {
                 id: 1,
                 user_id: 1,
                 listing_id: 4
                 },
                2: {
                 id: 2,
                 user_id: 3,
                 listing_id: 12
                 }
          }
  }
}


```