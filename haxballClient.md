# HaxballClient

An object that has these triggers:

## 1. `cancel()`

This function cancels the process of joining a room. Does nothing if not currently trying to join a room. 

## 2. `useRecaptchaToken(token)`

should be used to send the recaptcha token after `onRequestRecaptcha` event occurred. currently only working while creating a room. workaround: in order to send the token to try and join a recaptcha-protected room, cleanup old resources and use `Room.join` with the new token.

