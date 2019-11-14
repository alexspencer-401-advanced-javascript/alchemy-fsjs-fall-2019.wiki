# Read: Class 37 | Alex Spencer

## Article: Actions

### Material(s): https://redux.js.org/basics/actions

- Actions: "Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using `store.dispatch`"
- Actions themselves are pojos and must have at type, but not always a payload. For bigger applications, it may make sense to move them to other folders, which is what we've been doing with action creators. 
- You CAN use `store.dispatch`, but best to use { connect }. 