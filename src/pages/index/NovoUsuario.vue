<template>
  <section class="container">

  <div class="content">

    <TextoDinamico as="h1">Novo cadastro de cliente</TextoDinamico>

    <q-form @submit="validarDadosCadastro">
      <CampoTexto
        placeholder="Nome completo"
        :rules="validarNome"
        v-model="nome"
        type="text"
      />

      <CampoTexto
        placeholder="E-mail"
        :rules="validarEmail"
        v-model="email"
        type="text"
      />

      <CampoTexto
        placeholder="Telefone"
        :rules="validarTelefone"
        v-model="telefone"
        type="text"
      />
      <q-btn color="primary" type="submit">Cadastrar</q-btn>
    </q-form>

</div>

  </section>
</template>

<script setup>
import { ref } from 'vue';
import {useQuasar } from 'quasar';
import axios from 'axios';

import TextoDinamico from '@/components/TextoDinamico.vue'
import CampoTexto from '@/components/CampoTexto.vue'

const usuarios=ref([])

const nome = ref("")
const email = ref("")
const telefone = ref("")


const $q = useQuasar()

const url_api = "https://6a8529b09c451dc67a6351f4.mockapi.io/contatos"

const validarDadosCadastro = async () =>{

await axios.post(url_api,{
  nome:nome.value,
  email:email.value,
  telefone:telefone.value
})

  $q.notify({
    type: 'positive',
    message: 'Cadastrado com sucesso',
    position:"top",
    timeout:700
  })
}

 const validarNome = [
  (val) => !!val || "Campo obrigatório",
  (val) => (val && val.length >= 5) || "Campo deve ter mais de 5 caracteres"
]

const validarEmail = [
  (val) => !!val || "Campo obrigatório",
  (val) => /.+@.+\..+/.test(val) || "E-mail inválido"
]

const validarTelefone = [
  (val) => !!val || "Campo obrigatório",
  (val) => /^\d{10,11}$/.test(val) || "Telefone deve ter 10 ou 11 dígitos"
]
</script>

<style scoped>

.container{
  padding:3rem 2rem;
  background:#f2f2f2;
  }

  .content{
    background:white;
    padding:35px;
    display:flex;
    flex-direction:column;
    box-shadow:0 0 6px #00000050;
  }

  form{
    display:flex;
    flex-direction:column;
    gap:15px;
  }

h1 {
  text-align: center;
  margin: 2.5rem 0 1rem 0;
}
</style>
