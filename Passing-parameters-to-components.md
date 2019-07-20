# Declaring component parameters
Components define their parameters as "props" in the "export default" declaration - there one can define the name and type  and other attributes.
* two named parameters `props: ['userid','mail']`
* parameter with allowed types `props: { userid: [String, Number] }`
* parameter with attributes `props: { userid: { type: String, required: true } }`
* parameter with default `props: { userid: { type: String, default: 'Unknown User' } }`

# Passing parameters from parent
The parent Vue component can pass values, for example parameters declared in the parents data part, to the props declared in a component like this  
`<MyComponent`**`v-bind:userid`**:`id_declared_in_parents_data_struct`  
or short  
`<MyComponent`**`:userid`**:`id_declared_in_parents_data_struct`