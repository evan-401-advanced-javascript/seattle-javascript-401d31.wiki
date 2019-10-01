Redux guide:

**Actions** - payloads of information that are the only way to send information to your store. Send the info using `store.dispatch()`

**Reducers** - allow you to control how your application changes state based on actions. Redux only allows you to store state in a single object.

**Store** - holds the application state and gives us the following options:
* Allows access to state via `getState()`
* Allows state to be updated via `dispatch(action)`
* Registers listeners via `subscribe(listener)`
