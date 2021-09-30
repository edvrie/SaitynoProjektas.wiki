## On Local
Use `http://localhost:3000` before every endpoint.
## On Cloud
Use `https://saityno-projektas-nyqcd.ondigitalocean.app` before every endpoint.

---

## Endpoints

* GET Requests:
  * `/api/themes`
  * `/api/themes/{number}`
  * `/api/themes/{number}/posts`
  * `/api/themes/{number}/posts/{number}`
  * `/api/themes/{number}/posts/{number}/comments`
  * `/api/themes/{number}/posts/{number}/comments/{number}`

* POST Requests: 
  * `/api/themes`
  * `/api/themes/{number}/posts/`
  * `/api/themes/{number}/posts/{number}/comments`

* PATCH Requests: 
  * `/api/themes/{number}`
  * `/api/themes/{number}/posts/{number}`
  * `/api/themes/{number}/posts/{number}/comments/{number}`

* DELETE Requests:
  * `/api/themes/{number}`
  * `/api/themes/{number}/posts/{number}`
  * `/api/themes/{number}/posts/{number}/comments/{number}`
