<template>
  <div id="app">
    <GoldSilverCalc />
    <AppFooter />
  </div>
</template>

<script>
import GoldSilverCalc from './components/GoldSilverCalc.vue'
import AppFooter from './components/AppFooter.vue'

export default {
  name: 'App',
  components: {
    GoldSilverCalc,
    AppFooter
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
