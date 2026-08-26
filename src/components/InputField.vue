<script setup lang="ts">
  import { defineProps, defineModel } from 'vue'
   defineProps<{
    name: string
    label?: string
  }>()
  const model = defineModel()
</script>

<template>
  <label :for="name" v-if="label != null">{{label}}</label>
  <input :name="name" v-model="model"  :class="{ fullwidth: label == null }" />
</template>

<style scoped>
  input {
    grid-column: 2;
    padding: 4px 4px 4px 0;
    margin: 4px 4px 4px 0;
    background-color: #1d1f21;
    color: #efefef;
    border: 2px solid #1d1f21;
    border-radius: 3px;
  }
  label {
    grid-column: 1;
    margin: 8px 4px 8px 0;
  }
  .fullwidth {
    grid-column: 1 / -1;
  }
</style>
