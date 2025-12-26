<script>
  export default {}
</script>

<template>
    <button class="btn-page">
      <slot></slot>
    </button>

</template>

<style scoped>
button {
  background-color: #eb9c00;
  border-radius: 30px;
  padding: 10px 15px;
  color: black;
  border: none;
  transition: .2s;
}

button:hover {
  background-color: #733232;
  transition: .2s;
}
</style>