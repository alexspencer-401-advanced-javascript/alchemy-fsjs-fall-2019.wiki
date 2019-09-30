# Read: Class 13 (Part 1) | Alex Spencer

## Article 1: Basic Access Authentication

### Material(s): https://en.wikipedia.org/wiki/Basic_access_authentication

- "Basic access authentication is a method for a HTTP user-agent to provide a username and password when making a request."
- HTTP BA (basic authentication) is the easiest and simplest method for enforcing access controls. 
- "HTTP Basic authentication uses standard fields in the HTTP header, removing the need for handshakes"
- The one snag is that BA does not provide confidentiality for transmitted credentials. Rather, they're "encoded with Base64 in transit, but not encrypted or hashed in any way"
- BA needs to be sent as a header request, so the browser has to store credentials in cache to prevent the continual prompting of the user for their credentials.  