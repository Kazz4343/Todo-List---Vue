<script lang="ts" setup>
import type { Task } from '@/types';

const prop = defineProps<{
    tasks: Task[]
}>();

const emits = defineEmits<{
    toggleDone : [id:string]
    removeTask : [id:string]
}>()

</script>

<template>
    <TransitionGroup name="task-list" tag="div" class="task-list">
        <article v-for="task in prop.tasks" :key="task.id" class="flex justify-between bg-white rounded-sm py-4 my-1.5">
            <label class="ml-2">
                <input
                @input="emits('toggleDone', task.id)"
                :checked="task.done"
                type="checkbox" 
                />
                <span class="ml-1 " :class="{ done: task.done }">{{ task.title }}</span>
            </label>
            <button @click="emits('removeTask', task.id)" class="mr-2 hover:text-red-600 transition-colors ease-in-out">Remove</button>
        </article>
    </TransitionGroup>
</template>

<style scoped>
    .done {
        text-decoration: line-through;
    }

    .task-list-enter-active,
    .task-list-leave-active {
        transition: all 0.5s ease;
    }

    .task-list-enter-from,
    .task-list-leave-to {
        opacity: 0;
        transform: translateX(300px);
    }
</style>