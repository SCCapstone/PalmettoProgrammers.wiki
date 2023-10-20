## Libraries and Frameworks
- Frontend
    - React for the frontend framework.
    - Vite for building.
    - npm for package management package management.
    - [ ] TODO use bootstrap?
    - [ ] TODO ui framework?
- Backend
    - ASP.NET as the backend framework.
        - Microsoft.EntityFrameworkCore.Design and Npgsql.EntityFrameworkCore.PostgreSQL for .NET database access.
        - NuGet for package management.
    - PostgreSQL for the database.
    - xUnit test for backend unit and end to end testing (after POC).
    - [ ] TODO library needed for authentication?
    - [ ] TODO chat libraries?

## Deployment
- The frontend and backend will be deployed to an Azure app service. The Azure app service automatically pulls the latest git commit, builds, and starts the .NET project.
- Deploying the database will be done by Azure Database for PostgreSQL.

## Backend API Endpoints
### /posts
#### POST /posts
*Create a Post.*

Request Content:
- creator: UserID
- game: GameID
- dateAndTime TODO flesh out
- description: String
- tags: [list of Tag IDs]
- maxPlayers: Number

#### GET posts/{id}
*Get a Post*

Response Body:
- post: ID
- creator: UserID
- game: GameID
- dateAndTime TODO flesh out
- description: String
- tags: [list of Tag IDs]
- users: [list of UserID]
- maxPlayers: Number

#### PATCH /posts
*Update a Post*

Request Content: TODO discuss pachable features

#### DELETE /posts/{id}
*Delete a Post*

### /tags
Note: Deleting should probably be done automatically by the server, not the client.

#### POST /tags
*Create a Tag*

Request Content:
- name: string

#### GET /tags
*Query for a tag*
Params:
- query: string (the beggining of a tag, e.g. CS wlll match CS:GO)
Response Content:
- tags: [list of tags]

## /games
TODO

## /user
TODO

## Chat
TODO

## Backend Classes
- TODO UML

## Database
TODO

## Frontend
- The website will be a SPA.
- TODO views, pages, and urls.
- TODO need to create profile settings and acc management design to link to URL.

### URLS
- [https://forces-unite.com/register](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#sign-up-page)
- [https://forces-unite.com/login](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#sign-in-page)
- [https://forces-unite.com/home](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#home-page)
- [https://forces-unite.com/discovery](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#discovery-page)
- [https://forces-unite.com/social](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#social-page)
- [https://forces-unite.com/post](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#post-page)
- [https://forces-unite.com/group](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#group-page)
- [https://forces-unite.com/profile](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#user-profile-page)
- [https://forces-unite.com/create](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#create-page)
- [https://forces-unite.com/chat](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#chat-page)
- TODO add parameters

### Views
TODO

## Team Member Roles
TODO
