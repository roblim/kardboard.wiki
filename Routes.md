# Routes

## API Endpoints

### users
- POST /api/users - sign up

### session
- POST /api/session - log in
- DELETE /api/session - log out

### boards
- GET /api/users/:userId/boards - returns boards for board index
- GET /api/boards/:id - returns board 
- POST /api/boards - create board
- PATCH /api/boards/:id - rename board
- DELETE /api/boards/:id - delete board

### lists
- GET /api/boards/:boardId/lists - returns lists for list index
- POST /api/lists - create list
- PATCH /api/lists/:id - rename list
- DELETE /api/lists/:id - delete list

### cards
- GET /api/lists/:listId/cards - returns cards for card index
- GET /api/cards/:id - returns card
- POST /api/cards - create card
- PATCH /api/cards/:id - edit card
- DELETE /api/cards/:id - delete card

### comments
- GET /api/cards/:cardId/comments - returns comments for comments index
- POST /api/comments - create comment
- PATCH /api/comments/:id - edit comment
- DELETE /api/comments/:id - delete comment

### board_shares
- POST /api/board_shares - share board
- DELETE /api/board_shares/:id - unshare board

## Frontend Routes
- /#/login
- /#/signup
- /#/boards - boards index
- /#/boards/:boardId - board show
- /#/cards/:cardId - card detail show