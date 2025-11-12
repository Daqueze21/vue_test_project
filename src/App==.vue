composition api script
<script setup>
import { ref, onMounted } from 'vue';

const name = ref('Alex Rodriguez');
const status = ref('active');
const tasks = ref(['task one', 'task two', 'task three']);

const toggleStatus = () => {
  if (status.value === 'active') {
    status.value = 'pending';
  } else if (status.value === 'pending') {
    status.value = 'inactive';
  } else {
    status.value = 'active';
  }
};

const addTask = () => {
  if (newTask.value.trim() !== '') {
    tasks.value.push(newTask.value.trim());
    console.log("🚀 ~ addTask ~ newTask:", newTask.value);
    newTask.value = '';
  }
};

const removeTask = (taskToRemove) => {
  console.log("🚀 ~ removeTask ~ taskToRemove:", taskToRemove)
  tasks.value = tasks.value.filter(task => task !== taskToRemove);
  // tasks.value.splice(taskToRemove, 1);
};

onMounted(async () => {
  try{
    const response = await fetch('https://jsonplaceholder.typicode.com/todos');
    const data = await response.json();
    tasks.value = data.slice(0, 10).map(item => item.title);
  } catch {
    console.log('error fetching data')
  }
});
</script>

<template>
  <div>
    <h1>
      {{ name }}
    </h1>

    <p v-if="status === 'active'">Status is Active</p>
    <p v-else-if="status === 'pending'">Status is pending</p>
    <p v-else>Status is inactive</p>

    <form @submit.prevent="addTask">
      <label for="newTask">Add task</label>
      <input type="text" id="newTask" v-model="newTask" name="newTask" />
      <button type="submit">Submit</button>
    </form>

    <h3>Tasks:</h3>
    <ul>
      <li v-for="task in tasks" :key="task">
        <span>{{ task }}</span>
        <button @click="removeTask(task)">X</button>
      </li>
    </ul>

    <a v-bind:href="link">click to google</a>
    <a :href="link">click to google</a>
    <br />
    <button v-on:click="toggleStatus">change status</button>
    <button @click="toggleStatus">change status</button>
  </div>
</template>

<style scoped>
div {
  /* background-color: blue; */
  display: flex;
  flex-direction: column;
  padding: 20px;
}
h1 {
  color: #42b983;
}

form {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
</style>
