<template>
  <div>
    <input v-model="name" placeholder="Enter Name">
    <h2>Hello {{ name }}</h2>
  </div>
</template>

<script>
export default {
  data() {
    return { name: '' }
  }
}
</script>