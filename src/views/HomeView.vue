<script setup>
import { useTodoStore } from '@/stores/todo'
import { onMounted, ref } from 'vue'
import { RouterLink } from 'vue-router'

const todoStore = useTodoStore()
const todoText = ref('')
const loadingChk = ref(false)

onMounted(async () => {
  loadingChk.value = true
  await todoStore.loadTodos()
  console.log(todoStore.list)
  loadingChk.value = false
})

const addTodo = async (todoText) => {
  await todoStore.addTodo(todoText)
  todoText.value = ''
}

const editStatus = async (todoId, todoData) => {
  const updateData = {
    name: todoData.name,
    status: todoData.status,
  }
  await todoStore.editTodo(todoId, updateData)
}

const removeTodo = async (todoId) => {
  if(confirm("Sure ?")){
    await todoStore.removeTodo(todoId)
  }
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-8">
    <div class="max-w-2xl mx-auto">
      <!-- Header -->
      <h1 class="text-4xl font-bold text-gray-800 mb-8 text-center">Todo List</h1>
      
      <!-- Add Todo Section -->
      <div class="bg-white rounded-lg shadow-md p-6 mb-8">
        <div class="flex gap-2">
          <input 
            type="text" 
            v-model="todoText" 
            placeholder="Add a new todo..."
            class="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
          <button 
            @click="addTodo(todoText)"
            class="bg-blue-500 hover:bg-blue-600 text-white px-6 py-2 rounded-lg font-semibold transition"
          >
            Add
          </button>
        </div>
      </div>

      <!-- Loading State -->
      <h2 v-if="loadingChk" class="text-center text-lg text-gray-600 font-semibold">Loading..</h2>

      <!-- Todo List -->
      <div v-if="!loadingChk" class="space-y-3">
        <ul class="space-y-3">
          <li 
            v-for="todo in todoStore.list" 
            :key="todo.id"
            class="bg-white rounded-lg shadow-md p-5 hover:shadow-lg transition"
          >
            <div class="flex items-center gap-4 flex-wrap">
              <!-- Todo Name and Status -->
              <div class="flex-1 min-w-max">
                <p class="text-gray-800 font-medium">{{ todo.name }}</p>
                <p class="text-sm text-gray-500">Status: {{ todo.status }}</p>
              </div>

              <!-- Status Dropdown -->
              <select 
                v-model="todo.status" 
                @change="editStatus(todo.id, todo)"
                class="px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                <option value="">Select Status</option>
                <option v-for="status in todoStore.statuses" :key="status" :value="status">
                  {{ status }}
                </option>
              </select>

              <!-- Edit Button -->
              <RouterLink :to="{ name: 'todo-edit', params: { id: todo.id } }">
                <button class="bg-amber-500 hover:bg-amber-600 text-white px-4 py-2 rounded-lg font-semibold transition">
                  Edit
                </button>
              </RouterLink>

              <!-- Delete Button -->
              <button 
                @click="removeTodo(todo.id)"
                class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-lg font-semibold transition"
              >
                Delete
              </button>
            </div>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>