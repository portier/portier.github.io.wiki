This is the plan to support the defined [use cases](https://github.com/letsauth/letsauth.github.io/wiki/Use-cases).

## 1. Have a prototype with email login

To actually have a login websites use, we should strive to make a first broad prototypical implementation of something that can login. This is a MVP, it could be as easy as sending an email containing a confirmation link.

*Current prototypes:*
  
 1. https://github.com/stephank/authproto
 2. https://www.reddit.com/r/letsauth/comments/41lusx/minimal_prototype/

### 1.5 Make it useable

See if this can be iterated on to be already a valid replacement for sites that use Persona currently, without implementing BrowserID. All those sites need is a confirmed email adress, like passwordless.net provides (see also the [examples](https://github.com/letsauth/letsauth.github.io/wiki/Login-solution-example))

## 2. Implement BrowserID

Persona implements the [BrowserID protocol](https://developer.mozilla.org/en-US/Persona/Protocol_Overview). Re-implementing it would allow to create a drop-in replacement, that would still need changes on sites and IdPs (Identity Providers), but would be more comfortable and privacy conscious than the prototype in step one. This includes two things:

 1. Re-implementing the necessary parts of persona.org to provide a fallback IdP 
 2. Making the necessary changes to not become a single point of failure this time

## 3. Add additional login schemes

The main idea of Persona was that your email address is your identity. But there are other means than BrowserID to support that, like OpenID Connect.

## 4. Implement browser support

To enable BrowserID without the Fallback-IdP being the central anonymity proxy, we need the browser to talk directly to the primary IdP (the email provider). A plugin should do that, minimizing the privacy information leaked by using browserID, and getting rid of load time for JS and buttons by using browser UI.

This is important even if BrowserID were dropped before, as the central goal is to bake identity linked to your email into the browser.

## 5. Work on framework integration

Another selling point of Persona was the ease of integrating it into your site by numerous existing modules and gems for virtually all existing frameworks, including Wordpress and Rails. This project should strive to do the same (this does not have to be the last thing to do).