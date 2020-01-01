## API Endpoints

### Users
* `GET /users/current` returns logged in user id, username, email
* `POST /users/register` sign up
* `POST /users/login` log in

### Plants
* `GET /plants` returns array of plants
* `GET /plants/:plantId` returns single plant info

### Owned Plants
* `GET /ownedPlants/:userId` returns array of owned plants
* `POST /ownedPlants/:userId` adds a plant to the user's garden
* `PATCH /ownedPlants/:userId/:plantId` updates the specified ownedPlant
* `DELETE /ownedPlants/:userId/:plantId` deletes the specified ownedPlant