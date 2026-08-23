<template>
  <q-page class="flex justify-center full-height">
     <div>
       <TextoDinamico as="h1"> Bem-vindo!</TextoDinamico>
      <TextoDinamico as="p" style="margin:1.5rem"> Página inicial do sistema feitaa incialmente no desktop, migrada para o github <strong>CODESPACE</strong></TextoDinamico>

       <TextoDinamico as="p" style="margin:1.5rem">
         Criando sistemas incríveis com <strong> Quasar & VueJS </strong>
       </TextoDinamico>

     </div>
   </q-page>
</template>

<script setup>
import TextoDinamico from '@/components/TextoDinamico.vue';
</script>

<style scoped>
  h1,p{
    text-align:center;
  }

  h1{
    margin:10rem 0 0 0;
  }

  p{
    color:#00000070;
    font-size:1.1rem;
    margin:4px;
  }
</style>
