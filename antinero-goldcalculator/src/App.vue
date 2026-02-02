<template>
  <GoldCalculator />
</template>

<script>
import GoldCalculator from './components/gold.calculator.vue'

export default {
  name: 'App',
  components: {
    GoldCalculator
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}
</style>
