<script setup>
import { useTodoStore } from '@/stores/todo'
import { onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ref } from 'vue'

const todoStore = useTodoStore()
const route = useRoute()
const router = useRouter()

const inputName = ref(null)
const todoName = ref('')
const todoStatus = ref('')

// const todo = = todo

onMounted(async () => {
  await todoStore.loadTodo(route.params.id)
  console.log(todoStore.selectedTodo)

  if (todoStore.selectedTodo) {
    todoName.value = todoStore.selectedTodo.name
    todoStatus.value = todoStore.selectedTodo.status
  }
})

const saveTodo = async () => {
  const updateData = {
    name: todoName.value,
    status: todoStatus.value,
  }
  await todoStore.editTodo(route.params.id, updateData)
  router.back()
}
</script>

<template>
  <div class="min-h-screen flex items-center">
    <div class=" w-200 shadow-2xl mx-auto p-20 rounded-2xl">
      <div class="flex gap-2 font-bold">
        <button
          @click="router.back()"
          class="bg-red-500 p-2 rounded-lg text-white shadow-lg hover:bg-red-600 hover:scale-105 transition"
        >
          Back
        </button>
        <div
          class="bg-yellow-500 text-white shadow-lg w-100 text-center p-2 flex-1 rounded-lg text-2xl"
        >
          Edit
        </div>
      </div>

      <div class="mt-5 text-lg text-black bg-white w-fitpx-4 py-1 rounded-2xl">
        <p class="font-semibold"># {{ todoStore.selectedTodo.id }}</p>
      </div>
      <hr class="my-4" />
      <!-- Name -->
      <div v-if="todoStore.selectedTodo" class="mt-2 text-lg">
        <span class="font-semibold me-5">Name</span>
        <input
          type="text"
          v-model="todoName"
          :placeholder="todoStore.selectedTodo.name"
          required
          class="border-gray-100 rounded-lg w-full mt-1 p-2 bg-gray-100 focus:outline-none focus:ring-2 focus:ring-gray-300"
        />
      </div>
      <!-- Status -->
      <div class="mt-3 text-lg">
        <p class="font-semibold">Status</p>
        <select
          v-model="todoStatus"
          class="border-gray-100 rounded-lg w-full mt-1 p-2 bg-gray-100 focus:outline-none focus:ring-2 focus:ring-gray-300"
        >
          <option v-for="status in todoStore.statuses" :value="status">
            {{ status }}
          </option>
        </select>
      </div>
      <hr class="my-4" />
      <div>
        <button
          @click="saveTodo"
          class="bg-blue-500 p-2 w-full rounded-lg text-white hover:bg-blue-600 hover:scale-105 transition"
        >
          Save Edit
        </button>
      </div>
    </div>
  </div>
</template>
