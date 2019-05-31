## Router.param
- express.Router middleware
- Used for performing validation of parameter passed to the endpoint
- router.param('name', cb);

## Mongoose Middleware
- Four types
  - Save
  - Validate
  - Remove
  - Init
    - Synchronous
- Middleware for MongoDB queries
- Pre-save hooks don't work on updates