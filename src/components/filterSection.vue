<script>
export default {
  props: {
    modelValue: {
      type: String
    },
    options: {
      type: Array,
      default: () => []
    }
  },
  methods: {
    changeModelValue(event) {
      this.$emit('update:modelValue', event.target.value);
    }
  }
}
</script>

<template>
  <section class="section__select">
      <select :value="modelValue" @change="changeModelValue">
        <option disabled value="none">Выберите из списка</option>
        <option v-for="option in options" :key ='option.value' :value="option.value">{{option.name}}</option>
      </select>
      <slot></slot>
  </section>
</template>

<style scoped>
  select {
    background-color: inherit;
    color: white;
    padding: 10px 15px;
    border-radius: 30px;
  }
  option {
    color: black;
  }

</style>