<script setup>
import { useTodoStore } from '@/stores/todo'
import { onMounted } from 'vue'
import { useRoute } from 'vue-router'

const todoStore = useTodoStore()
const route = useRoute()

onMounted(async () => {
  await todoStore.loadTodo(route.params.id)
  console.log(todoStore.selectedTodo)
})
</script>

<template>
  <div>Edit</div>
</template>
