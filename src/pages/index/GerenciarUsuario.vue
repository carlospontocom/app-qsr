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
        <button @click="abrirModalEdicao = true">Editar</button>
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
          <q-btn
            flat
            label="Apagar"
            color="negative"
            @click="removerItem(idSelecionado)"
            v-close-popup
          />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <!---->
    <div class="q-pa-md q-gutter-sm">
      <q-btn label="modalToEditar" color="primary" @click="modalToEditar = true" />

      <q-dialog v-model="modalToEditar">
        <q-card style="width: 700px; max-width: 80vw">
          <q-card-section>
            <div class="text-h6">Atualizar cadastro</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <q-form class="column q-pt-lg q-pb-lg">
              <CampoTexto
                placeholder="Nome"
                v-model="nome"
                type="text"
                :rules="validarNome"
                outlined
              />
              <CampoTexto
                placeholder="E-mail"
                v-model="email"
                type="email"
                :rules="validarEmail"
                outlined
              />
              <CampoTexto
                placeholder="Telefone"
                v-model="telefone"
                type="tel"
                :rules="validarTelefone"
                outlined
              />

              <q-btn type="submit" @click="validarEdicao" label="Salvar" color="green"/>
            </q-form>
          </q-card-section>

          <q-card-actions align="right" class="bg-white text-teal">
            <q-btn flat label="Fechar" v-close-popup color="red"/>
          </q-card-actions>
        </q-card>
      </q-dialog>
    </div>
    <!--- apagar --->
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import TextoDinamico from '@/components/TextoDinamico.vue'
import CampoTexto from '@/components/CampoTexto.vue'

const nome = ref('')
const email = ref('')
const telefone = ref('')

const validarNome = [
  val => !!val || 'Campo obrigatório',
  val => (val && val.length >= 5) || 'Campo deve ter mais de 5 caracteres'
]

const validarEmail = [
  val => !!val || 'Campo obrigatório',
  val => /.+@.+\..+/.test(val) || 'E-mail inválido'
]

const validarTelefone = [
  val => !!val || 'Campo obrigatório',
  val => /^\d{10,11}$/.test(val) || 'Telefone deve ter 10 ou 11 dígitos'
]

//modal edição
const modalToEditar = ref(false)

const usuarios = ref([])
const showDialog = ref(false)
const abrirModalEdicao = ref(false)
const idSelecionado = ref(null)

const url_api = 'https://6a8529b09c451dc67a6351f4.mockapi.io/contatos'

const buscarDados = async () => {
  const response = await axios.get(url_api)
  usuarios.value = response.data
}

onMounted(() => {
  buscarDados()
})

const abrirDialog = id => {
  idSelecionado.value = id
  showDialog.value = true
}

const removerItem = async id => {
  await axios.delete(`${url_api}/${id}`)
  usuarios.value = usuarios.value.filter(item => item.id !== String(id))
}
</script>

<style scoped>
.container-card {
  padding: 20px;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 30px;
}

.item {
  border: 1px solid #00000040;
  padding: 35px;
  list-style: none;
}

.nome-usuario {
  font-size: 18px;
  font-weight: 800;
  letter-spacing: 1.05px;
  text-transform: uppercase;
}
</style>
