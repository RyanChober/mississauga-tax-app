<template>
  <AppNavbar />
  <TaxForm />
</template>

<script>
import AppNavbar from './components/AppNavbar.vue'
import TaxForm from './components/TaxForm.vue'

export default {
  name: 'App',
  components: {
    AppNavbar,
    TaxForm
  }
}
</script>
