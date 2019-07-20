# Vue.js hints
## Passing parameters to components
Components define their parameters as "props" in the "export default" declaration - there one can define the name and type
* two named parameters `props: ['param1','param2']`
* parameter with allowed types `props: { firstName: [String, Number] }`
* parameter with attributes `props: { firstName: { type: String, required: true } }`
