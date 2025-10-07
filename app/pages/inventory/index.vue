<template>
  <div>
    <h1>Inventory</h1>
    <v-data-table :headers="headers" :items="items">
      <template v-slot:item.action="{ item }">
        <v-btn color="primary" size="small" @click="viewItem(item)">VIEW</v-btn>
      </template>
    </v-data-table>
  </div>
</template>

<script setup>
// Ensure this page uses the default layout from app/layouts/default.vue
definePageMeta({ layout: 'default' })
const headers = [
  { text: 'ID', value: 'id' },
  { text: 'Name', value: 'name' },
  { text: 'Species', value: 'species' },
  { text: 'Diet', value: 'diet' },
  { text: 'Habitat', value: 'habitat' },
  { text: 'Actions', value: 'action',}
]

const items = [
  {
    id: 1,
    name: 'African Elephant',
    species: 'Loxodonta africana',
    diet: 'Herbivore',
    habitat: 'Savanna, Forests',
  },
  {
    id: 2,
    name: 'African Elephant',
    species: 'Loxodonta africana',
    diet: 'Herbivore',
    habitat: 'Savanna, Forests',
  },
  {
    id: 3,
    name: 'African Elephant',
    species: 'Loxodonta africana',
    diet: 'Herbivore',
    habitat: 'Savanna, Forests',
  },
    {
    id: 4,
    name: 'African Elephant',
    species: 'Loxodonta africana',
    diet: 'Herbivore',
    habitat: 'Savanna, Forests',
  },
    {
    id: 5,
    name: 'African Elephant',
    species: 'Loxodonta africana',
    diet: 'Herbivore',
    habitat: 'Savanna, Forests',
  },    
]

function viewItem(item) {
  // Replace this with your desired action
  alert(`Viewing: ${item.name}`)
}
</script>

<style>
</style>