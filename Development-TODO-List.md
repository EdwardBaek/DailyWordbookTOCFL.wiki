## Core Feature and Requirement/Specification

- UX/UI
  - Navigator
  - [ ] CSS Design and Decoration

- Word Card
  - [x] CSS - Decoration
  - Card Type
    - [x] Manage Types in better way
    - [x] Simple: Show all data 
    - [x] Show and hide 
    - [x] Flip Style Word Card List (Double-Sided)  
  - [X] Making Card by Directive as Component
  - [X] Use Ng Animation

- Words List by each Level(1 - 5 Level)
  - [x] Lazy loading or Display words to reduce client load
  - [x] Load word data from memory when reloading
  - [x] Load word data from Localstorage when reloading
  - [x] Load word data only when a level is changed
  - [x] Move to top
  
- Words List To Memorize words(from Score) which user answered wrong, or a user did know in Quiz(New words)
  - [ ] Present words list from a record by param(Words List set)
  - Words List with memorizing helper
  

- Quiz
  - Quiz-new: Quiz words from New words(New Words in the list)
    - [x] Select new words randomly
    - [x] No duplicated words
    - [x] Has 3 incorrect and 1 correct answer to each question, and also it has I don't know or not sure 
    - [x] No duplicated answer in each question
    - [ ] Present Quiz-re by param(Quiz set)
  - Quiz-re: Quiz words which user answered wrong or the user did know in Quiz for new words)
  - Score: Present correct and incorrect answers from the Quiz
    - [x] Present score
    - [x] Present correct and incorrect answer list
      - [ ] Has text: word and meaning(short format)
    - Link to Simple Words List
      - [ ] Transfer Words List set to Words List and Link to Quiz-re
    - Link to Quiz-re
      - [x] Transfer Quiz set to Quiz and Link to Quiz-re
- Record
  - Quiz Record: same as Score by each Quiz
    - [ ] Simple List for Record
  - Link to Quiz-re

- Management of User/User Data
  - Registration
    - Third Party Registeration
    - [ ] Google
    - [ ] Facebook
  - Login
  - Logout
  - Data management staregy

- Management of Quiz Record Data
  - [ ] Use Localstorage
  - [ ] Connect to Firebase as Database
  - [ ] Data set Design

- Testing
  - [x] Set the Test
  - [x] First Test
  - [x] Mock Http Test
  - [x] Async Function Test
  - [x] Service Test
    - [x] Word Data Service
    - [x] Quiz Service
  - [ ] Component Test
