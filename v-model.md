## v-model = v-bind+v-on

`<input v-model="username">`
`==`
`<input :value="username" @input="event => (username = event.target.value)"> `