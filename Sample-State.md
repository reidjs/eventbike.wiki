Create a basic illustration of your state shape. Think about what information you need to store for your app to work, and how best to organize it to minimize duplication and maximize ease of access.


      {
    entities: {
      events: {
        1: {
          id: 1,
          Title: "Apple Picking",
          img_url: "www.fake.com/img1.jpg",
          users_attending: [1, 2, 3],
          created_by: [1]

        },
        2: {
          id: 2,
          Title: "Biking around the block",
          img_url: "www.fake.com/img2.jpg",
          users_attending: [1, 2],
          created_by: [2]
        },
        3: {
          id: 3,
          Title: "Channeling your inner spirit",
          img_url: "www.fake.com/img3.jpg",
          users_attending: [1],
          created_by: [1]
        }
      }
    }
    users: {
      1: {
        id: 1,
        username: "Adam",
        events_attending: [1, 3]
      }
      2: {
        id: 2,
        username: "Bob",
        events_attending: [2]
      }
      3: {
        id: 3,
        username: "Charlie",
        events_attending: []
      }
    }
    errors: {
      login: [],
      submit_form: []
    }
    session: {
      currentUser: {
        id: 34,
        username: "Daniel"
      }
    }
  }