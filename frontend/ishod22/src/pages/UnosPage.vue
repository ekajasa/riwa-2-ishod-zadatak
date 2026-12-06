<template>
  <div class="q-pa-md">
    <div class="q-gutter-md" style="max-width: 300px">
      <q-input v-model="ime" label="ime" />
      <q-input filled v-model="prezime" label="prezime" />
<q-btn color="white" text-color="black" label="Spremi" @click="onClick" />
<q-card class="q-mt-md" v-if="rezultat">
      <q-card-section>{{ rezultat }}</q-card-section>
      </q-card>
  </div>
</div>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')
const rezultat = ref('')
function onClick() {
    rezultat.value = ime.value + ' ' + prezime.value
  console.log(rezultat.value)
}
</script>