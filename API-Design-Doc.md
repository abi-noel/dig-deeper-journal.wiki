I have no idea what I'm doing. This will be part devlog and part actual documentation. I just finished the [API Mapping in figma](https://www.figma.com/design/9HnNB6JyXMxLo610dvggL8/Hippy-Journal-App?node-id=82-103&p=f&t=RpYDJwnyB7uoKyxo-0), which helped me lay the foundation a bit.

## `GET api/check-session`

This will always be the first call made. It will occur whenever the app starts up (whatever that means). There has to be something in Angular that we can hook into that tells us when the app is loaded. Whenever that is, we hit this endpoint.

### Requirements

This endpoint needs to check for an existing session for the user. If the session exists, indicate to the frontend that they are logged in. If the session does not exist, they are not logged in.

How do we do that? I don't know.

Well it's been three weeks since I've worked on this. I made full-time and no longer have my Fridays to do my own thing anymore, so this is definitely gonna slow down. I need to start ending these planning/research sessions with next steps and what I'm thinking about doing because I completely forgot everything.