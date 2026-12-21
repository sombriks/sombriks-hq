---
layout: blog-layout.pug
date: 2026-12-21
tags:
  - posts
  - reactivity
  - javascript
  - composables
  - vue
draft: false
---
# State-Oriented REactivity with Vue.js

The STORE on vue is just perfection.

## The state of the art in reactive interfaces

[our previous article][previous] showcased how javafx dealt with reactivity. It
works fine, given the limitations imposed by java.

[previous]: /blog/0104-state-oriented-reactivity-with-javafx

Now, consider reactivity in javascript. Sure, it is not the nicest language in
the streets, but people are prototyping, experimenting the reactive paradigm in
it [for more than a decade][story].

[story]: /blog/0102-why-signals-won-reactivity

Thanks to that, we got pretty modern reactivity-aware implementations in the
javascript ecosystem:

- [Angular Signals](https://angular.dev/guide/signals)
- [SolidJS Signals](https://docs.solidjs.com/tutorial/signals/)
- [Vue Refs](https://vuejs.org/api/reactivity-core.html#ref)

While SolidJS can be considered a pioneer on this paradigm, Angular added it
more recently, without breaking backwards compatibility.

Vue.js is a bit of both, but took a more effective, focused approach. Let me
explain.

## Components and Composables

When you start writing reactive code, one thing start to catch your attention:
**There are fewer functions and more attributes.**

On javafx, the Component class gets the needed properties, the derived
bindings,annotated/injected _@FXML_ screen controls and the function to
initialized/weave everything together.

Angular goes like that too, lots of inputs, outputs, models, _computeds_,
regular signals and one or more effects to weave things.

You don't create a `validateUser` function, you reate a `validUser` computed.

Well, in vue.js, there is a thing called [SFC, Single-File Component][sfc], and
it simplifies the script down to the bare minimum to the "weaving" function
still needed to wire som event ingress and the declaration of the distinct
states needed:

[sfc]: https://vuejs.org/guide/scaling-up/sfc.html

```html
<script setup>
  import {computed, reactive} from 'vue'

  // ,,,
  const login = reactive({username: '', password: ''})

  const validLogin = computed(() => {
    if(login.username && login.password)
      return login
    return null
  })
  // ,,,
</script>
<template>
  <!-- ... --->
  <input v-model="login.username"/>
  <!-- ... --->
  <button type="submit" :disabled="!validLogin">Send</button>
  <!-- ... --->
</template>

```

Doesn't seem much on this simple example, but let's go deeper.

## The power of a writable computed

In reactivity, there is a thing called _data flow_. Ths was the main concern of
[the other kind of reactivity][rx].

[rx]: https://rxjs.dev/

But here, in state-oriented reactivity, the concern isn't about to control,
throttle or back-off streanms but to know the direction it takes in the state
network.

While usually state comes from base mutable refs and propagates to derived
states, sometimes make it _bidirectional_ is a welcome feature. For instance,
let's have a masked numeric field:

```html
<script setup>
import { ref, computed } from 'vue'

const amount = ref(4.5)

const formattedAmount = computed({
  get() {
    return amount.value.toLocaleString('pt-BR', {
      style: 'currency',
      currency: 'BRL'
    })
  },
  set(newValue) {
    const digitsOnly = newValue.replace(/\D/g, '')
    if (!digitsOnly) {
      amount.value = 0
      return
    }
    const capped = digitsOnly.slice(0, 5)
    amount.value = Number(capped) / 100
  }
})
</script>

<template>
  <div>
    <label>
      Amount:
      <input v-model="formattedAmount" type="text" />
    </label>
    <p>Raw value: <strong>{{ amount }}</strong></p>
  </div>
</template>
```

Think about the old ways to do this. You would need to know the input event and
wire it into the fomr control, now it's entirely abstracted into the current
state of the component.

And move the ref and the computed into a [composable][composable] to get even
more reusability.

[composable]: https://vuejs.org/guide/reusability/composables.html

## Remote Reactive State

Another reactive pattern where vue.js excels is the remote state.

In this one, the secret to make a great implementation of it is to keep in mind
that given an input state, the outcome is a _side effect_ of an output state.

Don't think about a request or a rpc call or a long-running I/O operation,
think about desired state.

Take this `useFetch` example from [this repo][game]:

[game]: https://github.com/sombriks/abcdiario

```javascript
import { ref, watch } from 'vue'

export function useFetch(req) {
  const carregando = ref(false)
  const erro = ref(null)
  const resultado = ref(null)

  const doRequest = async (req, _, onCleanup) => {
    erro.value = null
    resultado.value = null
    carregando.value = false

    if (!req) return

    const controller = new AbortController()
    let ativo = true

    onCleanup(() => {
      ativo = false
      controller.abort()
    })

    carregando.value = true
    try {
      const resposta = await fetch(req, { signal: controller.signal })
      if (!resposta.ok) {
        erro.value = new Error(`HTTP ${resposta.status}`)
      } else {
        const dados = await resposta.json()
        if (ativo) resultado.value = dados
      }
    } catch (e) {
      if (ativo) erro.value = e
      console.error(e)
    } finally {
      if (ativo) carregando.value = false
    }
  }

  watch(req, doRequest, { immediate: true, flush: 'sync' })

  return { carregando, erro, resultado }
}
```

The composable doesn't eposes the fetch function itself, but three output
states (_carregando, erro_ and _resultado_) and takes as input parameter a ref
called _req_.

The input is being watched, so whenever ypu want a new result, all you need is
to mutate _req_ in your original context. for example:

```javascript
//...

const urlDia = ref(null)

const dia = computed({
  get() {
    return urlDia.value
  },
  set(value) {
    if (!value) return
    const [ano, mes, dia] = value.toJSON().split('T')[0].split('-')
    urlDia.value = `${import.meta.env.BASE_URL}fases/${ano}/${mes}/${dia}.json`
  },
})
//...
const { resultado } = useFetch(urlDia)
//...

watch(resultado, () => {
  const recebida = resultado.value
  // ...
})
```

Whenever `urlDia` changes, the `resultado` will eventually change, once the
request completes with success. Then the `watch` applies any side effect needed
to handle the new incoming data.

And this is a key mindset change.

## Final Thoughts

If you go reactive, you get the cleanest, nicest powerful implementation by
choosing vue.js

A reactive codebase translates into better quality, even when using AI agents
to produce the code.

All yu need to do is to offer specs explaining how STORE works.

Happy hacking!
