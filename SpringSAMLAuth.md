# Adding Spring security

This is the tricky bit. There are a few points here...
- this is not easy to test without an IdP to hand
- Its not easy to get an IdP working
- If this doesn't work, its hard to tell if its the IdP or sP going wrong.

## Prereqs:
Simple SpringBoot webapp is working

## How SAML works reminder
The plan with SAML is that you can pass authentication off to a trusted 3rd party. This should in theory make you webapp simpler because it doesn't have to do very much it terms of authentication at all. SAML is designed to allow users in a directory of some description owned by one organisation access resources from another organisation without too much of the users' data being shared to the resource organisation. To do this the organisations exchange metadata (web endpoints and public keys) so they can verify each other and communicate securely. The 2 endpoints (identity and resource) never contact each other directly - all messages are given to the browser to pass over (generally via 302HTTP messages)

## Steps:
- Add Spring security bits to the webapp
