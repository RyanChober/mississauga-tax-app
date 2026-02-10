<template>
  <nav class="navbar">
    <div class="navbar-brand">
      <a href="https://www.mississauga.ca/" class="navbar-logo">Mississauga</a>
    </div>
    <div class="navbar-links">
      <a href="https://www.mississauga.ca/">Home</a>
      <a href="https://www.mississauga.ca/services-and-programs/">Services and programs</a>
      <a href="https://www.mississauga.ca/services-and-programs/property-taxes/apply-for-a-tax-rebate/">Tax Adjustment</a>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'AppNavbar',
};
</script>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background-color: #0066cc;
  color: white;
}

.navbar-logo {
  font-size: 1.5rem;
  text-decoration: none;
  color: white;
}

.navbar-links a {
  text-decoration: none;
  color: white;
  margin: 0 15px;
  font-size: 1.1rem;
}

.navbar-links a:hover {
  text-decoration: underline;
}
</style>