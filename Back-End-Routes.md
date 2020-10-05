# API Endpoints

### Users
- GET api/users
  - returns all users
- GET api/users/:userId
  - returns a user based on wildcard ID
- POST api/users
  - Sign-up for an account

### Collection
- GET api/collection
  - returns all existing collections
- GET api/collection/:itemId
  - returns a specific collection item.
- POST api/collection
  - creates a new collection
- POST api/collection/:itemId
  - creates a new collection item.
- PUT api/collection/:collectionId
  - edits an existing collection based on wildcard collectionId
- PUT api/collection/:collectionId/:itemId
  - edits an existing collection item based on wildcards collectionId & itemId
- DELETE api/collection/:collectionId
  - deletes an existing collection based on wildcard collectionId
- DELETE api/collection/:collectionId/:itemId
  - deletes an existing collection item based on wildcards collectionId & itemId
