<template>
  <section class="container">
    <TextoDinamico as="h1">Gerenciar usuário</TextoDinamico>

    <div class="container-card">
       <q-card v-for="usuario in usuarios" :key="usuario.id" class="item">
        <div>
          <p class="nome-usuario">{{ usuario.nome }}</p>
          <p>{{ usuario.email }}</p>
          <p>{{ usuario.telefone }}</p>
        </div>
        <button @click="abrirDialog(usuario.id)">X</button>
      </q-card>
     </div>

    <!-- Diálogo de confirmação -->
    <q-dialog v-model="showDialog" persistent>
      <q-card>
        <q-card-section class="row items-center">
          <q-avatar icon="delete" color="primary" text-color="white" />
          <span class="q-ml-sm">Deseja realmente apagar?</span>
        </q-card-section>

        <q-card-actions align="right">
          <q-btn flat label="Cancelar" color="primary" v-close-popup />
          <q-btn flat label="Apagar" color="negative" @click="removerItem(idSelecionado)" v-close-popup />
        </q-card-actions>
      </q-card>
    </q-dialog>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import TextoDinamico from '@/components/TextoDinamico.vue'

const usuarios = ref([])
const showDialog = ref(false)
const idSelecionado = ref(null)

const url_api = "https://6a8529b09c451dc67a6351f4.mockapi.io/contatos"

const buscarDados = async () => {
  const response = await axios.get(url_api)
  usuarios.value = response.data
}

onMounted(() => {
  buscarDados()
})

const abrirDialog = (id) => {
  idSelecionado.value = id
  showDialog.value = true
}

const removerItem = async (id) => {
  await axios.delete(`${url_api}/${id}`)
  usuarios.value = usuarios.value.filter(item => item.id !== String(id))
}
</script>


<style scoped>

  .container-card{
    padding:20px;
    display:grid;
    grid-template-columns:1fr 1fr 1fr;
    gap:30px;
  }

  .item{
    border:1px solid #00000040;
    padding:35px;
    list-style:none;
  }

  .nome-usuario{
    font-size: 18px;
    font-weight:800;
    letter-spacing:1.05px;
    text-transform:uppercase;
  }
</style>
