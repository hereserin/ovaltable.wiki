    {
       entities: {
         restaurant: {
           id: 47,
           restaurant_name: Mintons,
           max_capacity: 100,
           restaurant_description: "The place to be for a great dining experience and a live show!",
           dining_style: "Casual Elegant", 
           phone_number: "777-777-7777",
           website_url: "mintons.com", 
           dress_code: "Smart Casual", 
           physical_address: "206 W 118th St New York, NY 10026", 
           reviewIds: [
              1, 
              2
           ]
           },
         hours_of_operation: {
           1: { 
               id: 1, 
               day_of_week: "Wed", 
               time_block: "9:00pm", 
              },
           2: {
               id: 2, 
               day_of_week: "Wed", 
               time_block: "9:30pm",
              },
           3: {
               id: 3, 
               day_of_week: "Wed", 
               time_block: "10:00pm",
              },
         },
         reservations: {
           1: {
                id: 1, 
                party_size: 2, 
                date_and_time: 2018-09-30T22:00:00, 
              },
           2: {
                id: 2, 
                party_size: 5, 
                date_and_time: 2018-09-30T22:30:00,
              },
           3: {
                id: 3, 
                party_size: 4, 
                date_and_time: 2018-09-30T22:00:00,
              },
         },
         reviews: {
           1: {
                id: 1,
                user_id: 5, 
                dine_date: 2018-08-31, 
                review_body: "Nice cozy atmosphere, me and my date enjoyed the food drink and entertainment. Will definitely visit again",
                rating_overall: 5, 
                rating_food: 4, 
                rating_service: 4, 
                rating_ambiance: 4, 
                helpfulness_votes: 9, 
                created_at: 2018-08-31, 
              },
           2: {
                id: 2,
                user_id: 7, 
                dine_date: 2018-08-25, 
                review_body: "Beautiful live jazz music, clean, very good food, beautiful ambience. A place to go!",
                rating_overall: 5, 
                rating_food: 5, 
                rating_service: 5, 
                rating_ambiance: 5, 
                helpfulness_votes: 19, 
                created_at: 2018-09-01, 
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

