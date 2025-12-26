<script>

export default {
  props: {
    show: Boolean,
    default: false
  },
  methods: {
    hideWindow() {
      this.$emit('update:show', false);
    }
  }
}
</script>

<template>
  <div class="dialog" v-if="show" @click="hideWindow">
    <div class="content-dialog" @click.stop>
      <slot></slot>
    </div>
  </div>
</template>

<style scoped>
.dialog {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

.content-dialog {
  border-radius: 15px;
  width: 90%;
  max-width: 800px;
  overflow: hidden;
  position: relative;
  animation: scaleUp 0.3s ease;
}


</style>