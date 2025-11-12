//option api script
<script>
export default {
  data() {
    return {
      name: 'Alex Rodriguez',
      status: 'active',
      tasks: ['task one', 'task two', 'task three'],
      link: 'https:google.com',
    };
  },
  methods: {
    toggleStatus() {
      if (this.status === 'active') {
        this.status = 'pending';
      } else if (this.status === 'pending') {
        this.status = 'inactive';
      } else {
        this.status = 'active';
      }
    },
  },
};
</script>

<template>
  <div>
    <h1>
      {{ name }}
    </h1>

    <p v-if="status === 'active'">Status is Active</p>
    <p v-else-if="status === 'pending'">Status is pending</p>
    <p v-else>Status is inactive</p>

    <h3>Tasks:</h3>
    <ul>
      <li v-for="task in tasks" :key="task">{{ task }}</li>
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
  background-color: blue;
  display: flex;
  flex-direction: column;
}
h1 {
  color: #42b983;
}
</style>
