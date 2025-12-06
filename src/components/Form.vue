<script setup lang="ts">
import { ref } from 'vue'

const emits = defineEmits<{
    addTask: [newTask : string]
}>();

const newTask = ref('')
const error = ref('')

const onSubmit = () => {
  if (newTask.value.trim() !== '') {
    emits('addTask', newTask.value)
    newTask.value = ''
  } else {
    error.value = 'Task cannot be empty'
  }
}


</script>

<template>

    <form @submit.prevent="onSubmit" class="mt-7">
        <p class="ongoingTask w-fit text-xs text-gray-500 text-left px-1 border border-gray-200 rounded-md bg-white">
          Ongoing task
        </p>
      <div class="relative">
        <svg xmlns="http://www.w3.org/2000/svg"
       class="absolute left-3 top-6 -translate-y-1/2 w-5 h-5 text-gray-500"
       viewBox="0 0 640 640">
    <path d="M480 272C480 317.9 465.1 360.3 440 394.7L566.6 521.4C579.1 533.9 579.1 554.2 566.6 566.7C554.1 579.2 533.8 579.2 521.3 566.7L394.7 440C360.3 465.1 317.9 480 272 480C157.1 480 64 386.9 64 272C64 157.1 157.1 64 272 64C386.9 64 480 157.1 480 272zM272 416C351.5 416 416 351.5 416 272C416 192.5 351.5 128 272 128C192.5 128 128 192.5 128 272C128 351.5 192.5 416 272 416z"/>
        </svg>
        <input class='w-full bg-white h-8 mt-2 rounded-full px-9 shadow-2xl' v-model="newTask" @input="error = ''" >
      </div>
      <div class="btn-container">
        <small class="ml-2 text-red-600 mt-1"> {{ error }} </small>
        <button class="bg-blue-500 px-5 text-white rounded-full mt-2 hover:bg-blue-400 transition-colors ease-in-out mb-5" type="submit">
          Add
        </button>
      </div>
    </form>
</template>

<style scoped>
  .ongoingTask {
    box-shadow: 2px 2px 0 ;
  }

  .btn-container {
    display:flex;
    justify-content: space-between;
  }


</style>
