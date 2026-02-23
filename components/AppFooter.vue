<template>
  <footer class="footer">
    <p>
      © {{ year }} Gold & Silver Calculator · All Rights Reserved
    </p>
    <p class="sub">
      Author: Mark Harold D. Logmao | ITEW6 - Web Development Frameworks
    </p>
  </footer>
</template>

<script>
export default {
  name: 'AppFooter',
  data() {
    return {
      year: new Date().getFullYear()
    }
  }
}
</script>

<style scoped>
.footer {
  margin-top: 2rem;
  padding: 1rem 0;
  border-top: 1px solid #e5e7eb;
  color: #6b7280;
  font-size: 0.9rem;
}

.sub {
  margin-top: 0.3rem;
  font-size: 0.8rem;
}
</style>
