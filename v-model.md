## v-model = v-bind+v-on

`<input v-model="username">`
`==`
`<input :value="username" @input="event => (username = event.target.value)"> `

## modelValue / update:modelValue
props: ['modelValue'],

emits: ['update:modelValue']

- 자식 컴포넌트

`<input :value="modelValue" @input="event => $emit('update:modelValue', event.target.value)" type="text">`

- 부모 컴포넌트 

`<LabelInput :model-value="username" @update:model-value="value => (username = value)"></LabelInput>`

`==`

`<LabelInput v-model="username"></LabelInput>`

## non-props
inheritAttrs: fasle = 부모에서 전달한 이벤트 상속 안되게

-> $attrs사용해서 지정된 곳에 바인딩 가능

context.attrs 


***
https://vuejs.org/api/