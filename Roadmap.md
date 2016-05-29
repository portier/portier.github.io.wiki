This is the plan to support the defined [use cases](https://github.com/letsauth/letsauth.github.io/wiki/Use-cases).

## 1. Have a prototype with email login (&#10003;)

To actually have a login websites use, we should strive to make a first broad prototypical implementation of something that can login. This is a MVP, it could be as easy as sending an email containing a confirmation link.

*Current prototypes:*
  
 1. [Email authentication prototype](https://github.com/stephank/authproto)
 2. [Prototype with OIDC tokens](https://www.reddit.com/r/letsauth/comments/41lusx/minimal_prototype/)
 3. [Prototype with OIDC Implicit Flow](https://github.com/callahad/authbackend), [Demo](https://lademorp.herokuapp.com)

## 2. Build a good demo site showcasing the prototype

This includes designing about a proper default login UI

*Current Demo*: https://lademorp.herokuapp.com/

## 3. Make it production ready

The LA server needs to be secure enough and hardened to not be able to use it to generate spam  (+rate-limiting). Additional idea was to implement it in a language that allows to provide one binary file to self-hosters.

1. [LA server implementation in Rust](https://github.com/djc/ladaemon) (builds one binary)

## 4. Add additional login schemes

The main idea of Persona was that your email address is your identity. But there are other means than BrowserID to support that, like OpenID Connect.

*Current login schemes:*
  
 1. Email
 2. OpenID for gmail

## 5. Work on framework integration

Another selling point of Persona was the ease of integrating it into your site by numerous existing modules and gems for virtually all existing frameworks, including Wordpress and Rails. This project should strive to do the same (this does not have to be the last thing to do).

*Existing modules*:

 * [Ruby/Sinatra](https://github.com/onli/sinatra-browserid/tree/letsauth)