## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)

The following routes, defined in `App`, will render components after `NavBar`

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/boards`
  + `BoardsIndex`
    + `BoardIndexItem`
  + `BoardForm`
+ `/boards/:boardId`
  + `ListIndex`
    + `ListItem`
      + `CardItem`
        + `CardShow`
          + `CommentForm`
      + `CardForm`
    + `ListForm`
