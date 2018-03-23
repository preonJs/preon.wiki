- Modules
  - `@preon/preon`
    - public module
    - app create
    - configurations manage
    - middlewares and plugins load
    - routers(router middleware), controllers and services manage
  - `@preon/core`
    - core classes
    - utils and helper functions
  - `@preon/router`
    - offical router plugin
    - support `Decorator router` and `configurable` router
    - ```js
      // controllers/user.js
      import { router, prefix } from '@preon/router'
      import { auth, noauth } from '@preon/auth';

      @prefix('user')
      @auth()
      export default class User extends Context {
          @router(router.PLURAL) // /users
          getUsers(){

          }

          @router('/:id')  // /user/:id
          @noauth()
          getUserById(){

          }
      }

      // OR not recommanded
      @router('user', '/:id') // /user/:id
      export function getUserById() {
        // this to get context as well;
      }
      ```