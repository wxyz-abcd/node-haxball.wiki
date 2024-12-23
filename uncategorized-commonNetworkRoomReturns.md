# CommonNetworkRoomReturns

Contains the following callbacks:

* <details>
  <summary><u>cancel(): void</u></summary>

  This function cancels the process of joining a room. Does nothing if not currently trying to join a room. This function may also be used later to leave a room.

  <u>**Parameters:**</u> None.

  <u>**Return value:**</u> void.
</details>

* <details>
  <summary><u>useRecaptchaToken(token: string): void</u></summary>

  Should be used to send the recaptcha token after the `MissingRecaptchaCallbackError` error code is received. Currently only working while creating a room.
  Workaround: In order to send the token to try and join a recaptcha-protected room, clean up old resources and use `Room.join` with the new token.

  <u>**Parameters:**</u>

  - `token: string`: The recaptcha token.

  <u>**Return value:**</u> void.
</details>
