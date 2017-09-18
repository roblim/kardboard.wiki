# React Component Hierarchy

## Functional Component Hierarchy
- Root
  - App
    - NavBar
    - MainPage
    - Footer


## NavBar
- NavBar
  - Components:
    - SessionButtonsContainer + SessionButtons
      - State: session
    - BoardSearchContainer + BoardSearch
      - State: boards
    - LogOutModal

## MainPage Children

## Users
- SignupFormContainer + SignupForm
  - Route: /#/signup
  - State: users

## Boards
- BoardIndexContainer + Board Index
  - Route: /#/boards
  - State: boards
  - Components:
    - BoardIndexItem
    - BoardFormContainer + BoardForm

## Lists
- ListIndexContainer + ListIndex
  - Route: /#/boards/:id
  - State: lists, cards
  - Components:
    - ListItemContainer + ListItem
      - CardIndexContainer + CardIndex
      - CardItem
    - CardFormContainer + CardForm

## Cards
- CardDetailContainer + CardDetail
  - Route: /#/cards/:id/
  - State: cards, comments
  - Components:
    - CardFormContainer + CardForm
    - CommentFormContainer + CommentForm
    - CommentItemContainer + CommentItem

## Session
- SessionFormContainer + SessionForm
  - Route: /#/login, /#/signup
  - State: session, users
    