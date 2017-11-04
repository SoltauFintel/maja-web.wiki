# Parts of the Maja framework

* [Maja-web](Maja-web)
* Maja-mongo
* Maja-auth
* Maja-auth-mongo
* Maja-redis

The Maja framework is used for easy web app development. The web apps run in a Docker container on a web host. Some web apps need authorization (Facebook or Google login), most web apps want to store data (MongoDB) and some web apps need a cache (Redis). Maja-auth-mongo combines auth with MongoDB and adds a remember-me-feature for an automatic login process.