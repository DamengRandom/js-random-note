# Cookie vs Session vs Token

## Concepts:

- Cookie: Cookie is a tiny info which saved inside browser side

  -- Workflow:

      -- browser send http request to server
      -- server will start to do set-cookie action (incl: name, value)
      -- since from now on, all http requests will attach with cookie to do the server request

- Session: a technique which allows the communication between browser and server

- Session ID: the id for recognize the current communication between browser and server, it will be saved inside database

  -- Workflow:

      -- browser send http request to server
      -- server will start to create a session id, and add session id + session expire time into cookie, by doing set-cookie action
      -- browser will save session id + session expire time
      -- Since from now on, all communication will be tracked by session id + session expire time
      -- until session expired, server needs to regenerate the session id + session expire time after user keyin the login credentials in order to re-establish the communication between browser and server
      

- Token: Token occurs because of the headache of storing large amount of session id on server side, so we might have another option which is token to move the store logics from server side to client side (browser)

- JWT: JSON Web Token is a popular example of using token for handling the communication between browser and server (Header, Payload, Signature)

  -- Workflow:

      -- browser send http request to server
      -- server generates a jwt token and saves the jwt signature and cipher text, and send the jwt token back to browser to store
      -- browser stores the token (Eg: Could save into part of cookie header ~)
      -- Since from now on, all communication will be tracked by token + token expire time (no need username password again)
      -- until, token expired, server needs to regenerate the token + token expire time after user keyin the login credentials in order to re-establish the communication between browser and server
      -- Also implement the refresh token is a better security enhancement

Code example: [code demo](https://github.com/joschan21/modern-booking-system/blob/master/src/lib/auth.ts)
