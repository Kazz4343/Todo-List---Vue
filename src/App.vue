<script setup lang="ts">
import { ref } from 'vue'
import Form from './components/Form.vue'
import type { Task } from './types'
import TaskList from './components/TaskList.vue'

const message = ref('Vue App List')

const tasks = ref<Task[]>([])

const addTask = (newTask:string) => {
  tasks.value.push({
    id: crypto.randomUUID(),
    title: newTask,
    done: false,
  })
}

const toggleDone = (id:string) => {
  const task = tasks.value.find((task) => task.id === id);
  if (task) {
    task.done = !task.done
  }
}

const removeTask = (id:string) => {
  const index = tasks.value.findIndex((task) => task.id === id);
  if (index !== -1) {
    tasks.value.splice(index, 1)
  }
}

</script>

<template>
  <main>
    <h1 class="mt-5 text-5xl font-semibold text-green-400">{{ message }}</h1>
    
    <Form @add-task="addTask" />

    <TaskList :tasks @toggle-done="toggleDone" @remove-task="removeTask"/>  

    <h3 v-if="!tasks.length">Get Start by Create Your Own Task</h3>
    <h3 v-else>There is <span class="text-red-500">{{ tasks.length}}</span> task(s) pending</h3>
    {{ console.log(tasks) }}
  </main>
</template>

<style scoped>
  main {
    margin: auto;
    max-width: 400px;
    text-align: center;
  }
</style>
