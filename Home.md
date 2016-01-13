Authentication is one of the core pillars of today's web. It should be open and free.

Persona was a great protocol that suffered poor marketing and mishandling on Mozilla's part. That can be fixed.

We want Let's Auth to be a reboot of Persona. We want to learn from its mistakes.

### Our goals
 
 1. **Kill the password**
 2. Move authentication into the browser, if a first web-based solution would profit


### Principles
 
 1. Users do not have site-specific passwords, they only need their IdP credentials.
 2. Websites learn the user's identity (email address), but not necessarily any additional profile metadata.
 3. Users can freely choose their IdP, and may even self-host their own identity.
 4. RPs (websites) do not have to pre-register with the service or with any IdPs.
 5. Identity providers do not learn what sites their users are logging in to *
 6. Developers can integrate LA as easy as Persona

\* For #5, we will aim to minimize tracking by IdPs wherever possible, but we won't consider it a blocker if it is not possible. Per #3, privacy-conscious users are always free to choose a privacy-respecting IdP, or run their own, in order to avoid tracking.

### Failure Mode

How do we guard against failure of the project? 
 
 1. Self-hostable.
 2. Client endpoint must be configurable.
 2. We will expose raw email addresses, as Persona currently does.








