Following are the available endpoints:

USER
* `POST /api/user/token/`
* `POST /api/user/token/refresh/`
* `POST /api/user/register/`
* `POST /api/user/login/`
* `POST /api/user/logout/`
* `GET /api/user/profile/`
* `PATCH /api/user/profile/`
* `POST /api/user/password-reset/`
* `POST /api/user/password-reset-confirm/`
* `POST /api/user/follow/`
* `POST /api/user/unfollow/`

POST
* `GET /api/post/`
* `POST /api/post/`
* `GET /api/post/{pid}/`
* `PATCH /api/post/{pid}/`
* `DELETE /api/post/{pid}/`
* `GET /api/post/user/{uid}/`

COMMENT
* `GET /api/post/{pid}/comment/`
* `POST /api/post/{pid}/comment/`
* `GET /api/post/{pid}/comment/{cid}/`
* `PATCH /api/post/{pid}/comment/{cid}/`
* `DELETE /api/post/{pid}/comment/{cid}/`

LIKE
* `GET /api/post/{pid}/like/`
* `POST /api/post/{pid}/like/`
* `GET /api/post/{pid}/like/{lid}/`
* `DELETE /api/post/{pid}/like/{lid}/`