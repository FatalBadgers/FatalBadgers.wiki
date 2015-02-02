# Cookies

## Introduction
We chose to use $cookieStore for the ease of use on the front-end side as they are built in Yeoman.

> $cookieStore using session cookies means that data is persisted as cookies that are scoped to the session, i.e. not persistent. A cookie is scoped to the particular domain it is registered on, but may be shared between subdomains. The big deal about the cookie store is that those cookie values will be sent to the server for any requests to that domain. It would be shared between windows and tabs in the same session on the same domain.

## Cookies vs Tokens
For a more secure login, Tokens are a preferred solution. They require a back-end implementation using an Express Cookie Session, JSON Web Token, or a library of your choice.
[Cookie vs Token](https://raw.githubusercontent.com/FatalBadgers/Documentation/master/cookie-token-auth.png)

## Further reading
* [AngularJS CookieStore](https://docs.angularjs.org/api/ngCookies/service/$cookieStore)
* [Cookies vs Tokens](https://auth0.com/blog/2014/01/07/angularjs-authentication-with-cookies-vs-token/)
* [$window.sessionStorage vs $cookieStore](http://stackoverflow.com/questions/24069990/window-sessionstorage-vs-cookiestore)