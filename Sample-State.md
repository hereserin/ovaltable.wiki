```js

    {
       entities: {
         restaurants: {
          47: {
           id: 47,
           restaurantName: Mintons,
           maxCapacity: 100,
           restaurantDescription: "The place to be for a great dining experience and a live show!",
           diningStyle: "Casual Elegant", 
           phoneNumber: "777-777-7777",
           websiteUrl: "mintons.com", 
           dressCode: "Smart Casual", 
           physicalAddress: "206 W 118th St New York, NY 10026", 
           reviewIds: [ 1, 2 ], 
           hoursOfOperationIds: [ 1, 2, 3 ], 
           reservationsIds: [ 1, 2, 3 ], 
           }
         },
         hoursOfOperation: {
           1: { 
               id: 1, 
               dayOfWeek: "Wed", 
               timeBlock: "9:00pm", 
              },
           2: {
               id: 2, 
               dayOfWeek: "Wed", 
               timeBlock: "9:30pm",
              },
           3: {
               id: 3, 
               dayOfWeek: "Wed", 
               timeBlock: "10:00pm",
              },
         },
         reservations: {
           1: {
                id: 1, 
                partySize: 2, 
                dateAndTime: 2018-09-30T22:00:00, 
              },
           2: {
                id: 2, 
                partySize: 5, 
                dateAndTime: 2018-09-30T22:30:00,
              },
           3: {
                id: 3, 
                partySize: 4, 
                dateAndTime: 2018-09-30T22:00:00,
              },
         },
         reviews: {
           1: {
                id: 1,
                userId: 5, 
                dineDate: 2018-08-31, 
                reviewBody: "Nice cozy atmosphere, me and my date enjoyed the food drink and entertainment. Will definitely visit again",
                ratingOverall: 5, 
                ratingFood: 4, 
                ratingService: 4, 
                ratingAmbiance: 4, 
                helpfulnessVotes: 9, 
                createdAt: 2018-08-31, 
              },
           2: {
                id: 2,
                userId: 7, 
                dineDate: 2018-08-25, 
                reviewBody: "Beautiful live jazz music, clean, very good food, beautiful ambience. A place to go!",
                ratingOverall: 5, 
                ratingFood: 5, 
                ratingService: 5, 
                ratingAmbiance: 5, 
                helpfulnessVotes: 19, 
                createdAt: 2018-09-01, 
              },
       },
         ui: {
           loading: true/false
                },
         errors: {
           login: ["Incorrect username/password combination"],
         },
         session: { currentUserId: 1 }
      }
