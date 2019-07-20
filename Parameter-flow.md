# Declaring component parameters
Components define their parameters as "props" in the "export default" declaration - there one can define the name and type  and other attributes.
* two named parameters `props: ['userid','mail']`
* parameter with allowed types `props: { userid: [String, Number] }`
* parameter with attributes `props: { userid: { type: String, required: true } }`
* parameter with default `props: { userid: { type: String, default: 'Unknown User' } }`

# Passing / Binding parameters from parent
The parent Vue component can pass values, for example parameters declared in the parents data part, to the props declared in a component like this 
 
`<MyComponent`**`v-bind:userid`**:`id_declared_in_parents_data_struct`  
or short  
`<MyComponent`**`:userid`**:`id_declared_in_parents_data_struct`  

The _v-bind_ instruction can also be used within html tags to bind parameter values to their tag-attributes - this example shows a conditional binding of an CSS-class in case an attribute is set to true  

`<div v-bind:class="{'css-is-logged-in'}:user.loggedin"`

Here the CSS class _css-is-logged-in_ is bind to the div in case the parameter _user.loggedin_ is set to true

# Events
## Handling events
Listening to changes and act on them is done using the _v-on_ attribute within an element (f.e. an input or button). Within this attribute a reference to method is declared, which handles the action  
`<input type="checkbox" v-on:change="markLoggedIn"`  
The method is declared in the _export default_ script part  

`methods: {markLoggedIn(){console.log('Logged in');}}`

## Passing events to parent
Typically the state is stored in the main Vue-App component, while child components or components even deeper within the application tree can manipulate those state. Operations on those state (CRUD) thus should be implemented in the main component. To achieve this, child components can emit an event which the main component listens for
### Emitting an event
A child component can emit an event an pass a payload like this  
`@click="$emit('logged-in',userid)"`  
  
_@click_ is a shorthand for _v-on:click_
### Catch the event
The event is catched again using the _v-on_ attribute within the parent template where the child component is included  
`<loginChildComponent v-on:logged-in="handleLoggedIn"/>`  

or it can be reemitted using _v-on_ the same way like it is done in the child component   
`<loginChildComponent v-on:logged-in="$emit('logged-in',userid)"/>`

# Submitting values
Values are submitted using basic HTML form tag, whereas the single input elements are bound to the data using the _v-model_ directive. The form itself needs an event handler declared for submitting the forms values using the _@submit_ shorthand attribute  
```html
<form @submit="submitForm">
<input type="text" v-model="title" name="title" placeholder="title...">
<input type="submit" value="save">
</form>
```  

The handling method is added to _export default_ methods' block and gets the event passed as parameter. Important - prevent the default handling in case to omit the default flow (reload of the page)  
```javascript
methods: {
 submitForm(e) {
  e.preventDefault();
  const newObject = {title: this.title};
  // send to parent
  this.$emit('new-submit',newObject);
  // clear input
  this.title = '';
  }
}
```