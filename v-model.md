## v-model = v-bind+v-on

`<input v-model="username">`
`==`
`<input :value="username" @input="event => (username = event.target.value)"> `

## modelValue / update:modelValue
props: ['modelValue'],
emits: ['update:modelValue']
-부모 컴포넌트

`<LabelInput`
	`:model-value="username"`
	`@update:model-value="value => (username = value)"`
`></LabelInput>`
==
`<LabelInput v-model="username"></LabelInput>`