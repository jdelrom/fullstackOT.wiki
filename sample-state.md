{ 
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: 'pizzaPlace',
        reviews_id: [40, 44, 4],
      }
    },
    reservations: {
      2: {
        user_id: 23,
        restaurant_id: 1,
        party_size: 2,
        book_time: "7:00PM",
        book_date: "05/30/2019",
      },
      
      3: {
          user_id: 12,
          restaurant_id: 1,
          party_size: 3,
          book_time: "6:30PM",
          boom_date: "05/29/2019",
      }, 
      
      3: {
          user_id: 12,
          restaurant_id: 1,
          party_size: 3,
          book_time: "6:30PM",
          boom_date: "05/29/2019",
      }, 
    },
    reviews: {
      40: {
        user_id: 23,
        restaurant_id: 1,
        rating: 3,
        comment: "it's just not NY pizza",
      },
      
      44: {
          user_id: 20,
          restaurant_id: 1,
          rating: 5,
          comment: "best chicken parm EVER", 
      },

      4: {
          user_id: 12,
          restaurant_id: 1,
          rating: 4,
          comment: "great happy hour",
      },
    },
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ["Incorrect username/password"],
    reservationsForm: ["Invalid reservation"],
  },
  
  session: {
    id: 23,
    fname: "timon",
    lname: "poomba"
  }
}