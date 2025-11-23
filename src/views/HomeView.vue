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
}

const editStatus = async (todoId, todoData) => {
  const updateData = {
    name: todoData.name,
    status: todoData.status,
  }
  await todoStore.editTodo(todoId, updateData)
}
</script>

<template>
  <div>
    Todo List
    <div>
      <input type="text" v-model="todoText" />
      <button @click="addTodo(todoText)">Add</button>
    </div>
    <h2 v-if="loadingChk">Loading..</h2>
    <ul>
      <li v-for="todo in todoStore.list">
        {{ todo.name }} {{ todo.status }}
        <select v-model="todo.status" @change="editStatus(todo.id, todo)">
          <option value="">Select Status</option>
          <option v-for="status in todoStore.statuses" :value="status">
            {{ status }}
          </option>
        </select>
        <RouterLink :to="{ name: 'todo-edit', params: { id: todo.id } }">
          <button>Edit</button>
        </RouterLink>
        <button>Delete</button>
      </li>
    </ul>
  </div>
</template>
