```javascript
{
  entities: {
    users: {
      15: {
        id: 15,
        username: "Thomasshelby",
        email: "tommy@peaky.com"
      },
    },
    projects: {
      1: {
        id: 1,
        title: "Phonocut: Home Vinyl Recorder",
        sub_title: "Oldies Made New",
        total_pledged: 32342,
        goal_amount: 125000,
        num_backers: 120,
        days_left: 6,
        loved: true,
        location: "Newport Beach, CA",
        campaign: "The Ladder is a completely new take on escape rooms: a 90-minute, fully replayable and 
         choice-driven immersive narrative experience. Your group will collectively take on the role of a new 
         employee at Nutricorp, a vitamin company with a dark secret to hide. The game tracks your 50-year 
         career climbing the corporate ladder—starting in 1949 and ending in 1999—as you progress from the 
         windowless mailroom in the basement to that coveted corner office. It’s How to Succeed in Business 
         Without Really Trying meets American Psycho.",
        about: Hatch Escapes was founded by childhood friends Terry Rolapp and Tommy Wallach, who met at a 
         summer program for writing musical theater. Terry Rolapp spent the aughts in New York City racking up 
         degrees and passing time as a playwright, a composer, a graphic artist, a high school teacher, and a 
         professor of art criticism at NYU. ,
        user_id: ,
        category_id: 7,
        creatorId: 13,
      },
    },
    backings: {
      10: {
        id: 10,
        user_id: 4,
        reward_id: 3,
        project_id: 47
      },
      categories: {
      1: {
        id: 1,
        category_name: "Arts",
      },
    },
    rewards: {
      1: {
        id: 2,
        amount: 1,
        desc: "Join the Prepd Community",
        subdesc: "Help us bring the prepd Skillet to life! You'll get exclusive updates on all of our progress."
        delivery: "Nov 2019",
        shipping: "Only United States",
        num_backers: 48,
        project_id: 2,
      },
      2: {
        id: 3,
        amount: 1,
        desc: "The Prepd Skillet - 10 inch",
        subdesc: "The ultimate cast-iron skillet in the perfect size for everyday use."
        delivery: "May 2020",
        shipping: "Only United States",
        num_backers: 123,
        project_id: 2,
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"], 
    signup: ["The password you entered is not long enough."]
    newProjectForm: ["Your project must have a name."],
    editProjectForm: ["Field cannot be left blank."],
    pledgeForm: ["Pledge amount must be greater than zero."],
  },
  session: { currentUserId: 25 }
}
```