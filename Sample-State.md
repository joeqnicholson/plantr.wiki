```javascript
{
  entities: {
    users: {
      35: {
        id: 35,
        userName: "Jimbo"
      },
      403: {
        id: 403,
        userName: "Tommy"
      },
    },
    plants: {
      1: {
        id: 1,
        name: "Snake Plant",
        latinName: "Sansevieria trifasciata",
        soil: "Soil description",
        light: "Indirect",
        water: 75,
        frequency: 1,
        tips: "Some tips for plant care"
      },
      2: {
        id: 2,
        name: "Imaginary Plant",
        latinName: "Lorem ipsum plantum",
        soil: "Soil description",
        light: "Indirect",
        water: 200,
        frequency: 4,
        tips: "Some tips for plant care"
      }
    },
    ownedPlants: {
      7: {
        id: 7,
        userId: 35,
        plant:
          {
             id: 1,
             name: "Snake Plant",
             latinName: "Sansevieria trifasciata",
             soil: "Soil description",
             light: "Indirect",
             water: 75,
             frequency: 1,
             tips: "Some tips for plant care"
          },
        nickname: "Lucy"
      },
     12: {
       id: 12
       userId: 35,
       plant:
          {
            id: 2,
            name: "Imaginary Plant",
            latinName: "Lorem ipsum plantum",
            soil: "Soil description",
            light: "Indirect",
            water: 200,
            frequency: 4,
            tips: "Some tips for plant care"
          },
       nickname: "Jimbo"
     }
    }
  },
  ui: {
    modal: "login"
  },
  errors: {
    login: ["Sorry, invalid username or password!"]
  },
  session: {
    isAuthenticated: true,
    isSignedIn: true,
    userId: 35
  }
}
```