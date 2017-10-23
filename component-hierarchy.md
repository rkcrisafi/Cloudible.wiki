# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `BookIndexPage`

## NavBar
+ `NavBar`
  + Logo
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`
    + `PageLinks`


**Note:** All other components are rendered inside of `MainPage`

## Books
+ `BooksIndexContainer` + `BooksIndex`
  + Route: `/#/`
  + State: `books`, `users`
  + Components:
      + `BookIndexItem`
        + State: `books[:id]`, `users[:id]`, `ui`

+ `ProfileIndexContainer` + `LibraryIndex`
  + Route: `/#/library`
  + State: `books`, `users`
  + Components:
    + `BookIndexItem`
      + State: `books[:id]`, `users[:id]`, `ui`

+ `BookShowContainer` + `BookShow`
  + Route: `/#/books/:bookId`
  + State: `books[:id]`, `users[:id]`, `ui`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`

## BooksSearch
+ `BookSearchIndexContainer` + `BookSearchIndex`
  + Route: `/#/`
  + State: `ui`
  + Components:
    + `BookSearchIndexItem`
    + State: none (will be made with separate ajax)
