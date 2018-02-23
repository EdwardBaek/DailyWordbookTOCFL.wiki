## Core Feature and Requirement/Specification

- UX/UI
  - Navigator
  - [ ] CSS Design and Decoration

- Words List by each Level(1 - 5 Level)
  - [x] Lazy loading or Display words to reduce client load
  - [x] Load word data from memory when reloading
  - [x] Load word data from Localstorage when reloading
  - [x] Simple Words Card List for all words at each level
  - [x] Flip Style Word Card List
    - [x] CSS - Decoration 
  - [ ] Making Card by Directive as Module
  
- Words List To Memorize words(from Score) which user answered wrong, or user did know in Quiz(New words)
  - [ ] Present words list from record by param(Words List set)
  - Words List with memorizing helper
  - [ ] Hide and show up meaning and sound part by click

- Quiz
  - Quiz-new: Quiz words from New words(New Words in the list)
    - [ ] Select new words randomly
    - [ ] No duplicated words
    - [ ] Has 3 incorrect and 1 correct answer to each question, and also it has I don't know or not sure 
    - [ ] No duplicated answer in each question
    - [ ] Present Quiz-re by param(Quiz set)
  - Quiz-re: Quiz words which user answered wrong or user did know in Quiz for new words)
  - Score: Present correct and incorrect answers from the Quiz
    - [ ] Present score
    - [ ] Present correct and incorrect answer list
      - [ ] Has text: word and meaning(short format)
    - Link to Simple Words List
      - [ ] Transfer Words List set to Words List and Link to Quiz-re
    - Link to Quiz-re
      - [ ] Transfer Quiz set to Quiz and Link to Quiz-re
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
  - [x] Set the test
  - [x] First testing
  - [ ] Mock Http test
