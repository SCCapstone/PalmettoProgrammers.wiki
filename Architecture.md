## Libraries and Frameworks
- Frontend
    - React for the frontend framework.
    - Vite for building.
    - npm for package management package management.
    - [ ] TODO ui framework? bootstrap or another? tailwhind for css?
        - see https://themesberg.com/blog/design/tailwind-css-vs-bootstrap
- Backend
    - ASP.NET as the backend framework.
        - NuGet for package management.
        - Database libraries:
            - Microsoft.EntityFrameworkCore.Design
            - Npgsql.EntityFrameworkCore.PostgreSQL
            - Microsoft.EntityFrameworkCore
            - Microsoft.EntityFrameworkCore.Tools
        - Authentication libraries:
            - Microsoft.AspNetCore.Authentication.JwtBearer
            - Microsoft.AspNetCore.Identity.EntityFrameworkCore
            - Microsoft.AspNetCore.Identity
        - Microsoft.AspNetCore.SignalR for chatting with websockets.
    - PostgreSQL for the database.
    - xUnit test for backend unit and end to end testing (after POC).

## Deployment
- The frontend and backend will be deployed to an Azure app service. The Azure app service automatically pulls the latest git commit, builds, and starts the .NET project.
- Deploying the database will be done by Azure Database for PostgreSQL.

## Backend API Endpoints
All are prefixed with /api

### /posts
#### POST /posts
*Create a Post.*

Request Content:
- game: GameID
- scheduledFor: string (dateandtime ISO 8601)
- description: String
- tags: [list of Tag IDs]
- maxPlayers: Number

#### GET /posts/{id}
*Get a Post*

Response Body:
- post: ID
- creator: UserID
- game: GameID
- scheduledFor: string (dateandtime ISO 8601)
- description: String
- tags: [list of Tag IDs]
- users: [list of UserID]
- maxPlayers: Number
- chat: ID

#### DELETE /posts/{id}
*Delete a Post*

#### POST /posts/users/
*Add a user to a post*

Request:
- User: id

#### DELETE /posts/users/{id}
*Remove a user from a post*

### /tags
Note: Deleting be done (automatically) by the server, not the client.

#### POST /tags
*Create a Tag*

Request Content:
- name: string

Response Content:
- id: string
- name: string

#### GET /tags/{id}
*Get a tag*

Response Content:
- id: string
- name: string

#### GET /tags
*Query for a tag*

Params:
- query: string (the beggining of a tag, e.g. mi will match mic)
Response Content:
Response Body:
- [list of tags]

### /games
#### POST /games
*Create a game*

Request Content:
- name: string

Response Content:
- id: string
- name: string

#### GET /games/{id}
*Get a game*

Response Content:
- id: string
- name: string

#### GET /games
*Query for a game*

Params:
- query: string (the beggining of a games, e.g. CS will match CS:GO)
Response Body:
- [list of games]

### /user
#### GET /user/{id}
*Get user info*

Response Content:
- username: string
- age: number
- bio: string
- tags: [tags]
- games: [games]
- friends: [users]
- posts: [posts]
- groups: [groups]

#### PATCH /user/{id}
*Set user info*

Requries authentication.

Possible Request Content:
- age: number
- bio: string
- tags: [tags]
- games: [games]

### /accounts
*Manage accounts*

#### GET /accounts/auth
*Authenticate*

Request:
- username: string
- password: string

Response:
- token: string

#### POST /accounts
*Create an account*

Request:
- username: string
- password: string

Response:
- id: string
- username: string

#### GET /accounts/{id}
*Get user account info*

Response:
- id: string
- username: string

#### POST /accounts/{id}
*Update user account info*

Request:
- password: string

### /groups
#### POST /groups
*Create a Group.*

Request Content:
- creator: UserID
- description: String
- tags: [list of Tag IDs]

#### GET /groups/{id}
*Get a Group*

Response Body:
- group: ID
- creator: UserID
- description: String
- tags: [list of Tag IDs]
- users: [list of UserID]
- chat: ID

#### DELETE /groups/{id}
*Delete a Group*

#### POST /groups/users/
*Add a user to a group*

Request:
- user: id

#### DELETE /groups/users/{id}
*Remove a user from a group*

### /chats
Note: Chat creation done when posts, groups, and players are connected, the client shouldn't be the creator. Similarly, Chat deletion is handled by the server.

#### POST /chats/{id}/messages
*Post a chat message*

Request:
- message: string

#### GET /chats/{id}/messages
*Get a chat messages*

Params:
- limit: int *The maximum number of results to return (for pagination)*
- offset: int *The index of the first returned result (for pagination)*

Response:
- list of messages with:
    - createdAt: string (dateAndTime)
    - user: ID
    - content: string

### /search
*For searching posts, users, and groups*

### /search/posts
Params:
- (optional) games: comma seperated string *E.g. CS:GO,Dota 2*
- (optional) after: string with ISO time
- (optional) requiredPlayers: num
- (optional) tags: comma seperated string
- (optional) text: string
- sort: comma deliniated string with asc/desc *E.g. "time:asc,players:desc"*
- limit: int *The maximum number of results to return (for pagination)*
- offset: int *The index of the first returned result (for pagination)*

Response:
- array of [posts](#get-postsid)

### /search/users
Params:
- (optional) username: string
- (optional) olderThan: num *age*
- (optional) games: comma seperated string *E.g. CS:GO,Dota 2*
- (optional) tags: comma seperated string
- (optional) text: string *text in bio*
- sort: comma deliniated string with asc/desc *E.g. "time:asc,players:desc"*
- limit: int *The maximum number of results to return (for pagination)*
- offset: int *The index of the first returned result (for pagination)*

Response:
- array of [users](#get-userid)

### /search/groups
Params:
- (optional) name: string
- (optional) games: comma seperated string *E.g. CS:GO,Dota 2*
- (optional) minPlayers: num *the minimum amount of players in the group*
- (optional) tags: comma seperated string
- (optional) text: string *text in bio*
- sort: comma deliniated string with asc/desc *E.g. "time:asc,players:desc"*
- limit: int *The maximum number of results to return (for pagination)*
- offset: int *The index of the first returned result (for pagination)*

Response:
- array of [groups](#get-groupsid)

## Database
TODO

## Frontend
- The website will be a SPA.
- TODO views, pages, and urls.
- TODO need to create profile settings and acc management design to link to URL.

### URLS
- [https://forcesunite.com/register](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#sign-up-page)
- [https://forcesunite.com/login](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#sign-in-page)
- [https://forcesunite.com/home](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#home-page)
- [https://forcesunite.com/discover?q=non-toxic&filter=counter-strike-global-offence&tag=profressional&tag2=dust-ll&start_date=2023-09-23&end_date=2023-09-25](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#discovery-page)
- [https://forcesunite.com/social](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#social-page)
- [https://forcesunite.com/discover/post/scrims-at-700-pm-tonight](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#post-page)
- [https://forcesunite.com/discover/group/ColumbiaGamers](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#group-page)
- [https://forcesunite.com/profile/FriendlyFred](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#user-profile-page)
- [https://forcesunite.com/create](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#create-page)
- [https://forcesunite.com/chat/6](https://github.com/SCCapstone/PalmettoProgrammers/wiki/Design#chat-page)
- TODO add parameters

### Views
TODO

## Team Member Roles
TODO
