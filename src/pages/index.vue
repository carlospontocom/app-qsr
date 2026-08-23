<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
          @click="toggleLeftDrawer"
        />
        <q-toolbar-title>AppQV</q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" bordered>
      <q-list>
        <q-item-label header>Navegação</q-item-label>

        <!-- Links principais -->
        <EssentialLink
          v-for="link in linksList"
          :key="link.label"
          v-bind="link"
        />

        <!-- Submenu de Usuário -->
        <q-expansion-item icon="person" label="Usuário" caption="Gerenciar">
          <EssentialLink
            v-for="sublink in usuarioLinks"
            :key="sublink.label"
            v-bind="sublink"
          />
        </q-expansion-item>
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
import EssentialLink from '@/components/EssentialLink.vue'

const linksList = [
  {
    label: 'Início',
    caption: 'Página inicial',
    icon: 'home',
    link: '/'
  }
]

const usuarioLinks = [
  {
    label: 'Adicionar usuário',
    caption: 'Novo cadastro',
    icon: 'person_add',
    link: '/NovoUsuario'
  },
  {
    label: 'Gerenciar usuário',
    caption: 'Lista e edição',
    icon: 'manage_accounts',
    link: '/GerenciarUsuario'
  }
]

const leftDrawerOpen = ref(false)

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
