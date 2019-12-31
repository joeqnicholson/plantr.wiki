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
        plantId: 1,
        nickname: "Lucy"
      },
     12: {
       id: 12
       userId: 35,
       plantId: 2,
       nickname: "Jimbo"
     }
    }
  },
  ui: {
    modal: "login"
  },
  errors: {
    session: ["Sorry, invalid username or password!"],
    ownedPlants: ["You can't add this plant!"]
  },
  session: {
    isAuthenticated: true,
    isSignedIn: true,
    userId: 35
  }
}
```