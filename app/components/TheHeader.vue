<script setup lang="ts">
const navLinks = [
  { name: 'Home', path: '/' },
  { name: 'Crypto', path: '/services/crypto' },
  { name: 'Tourism', path: '/services/tourism' },
  { name: 'About', path: '/about' },
  { name: 'Contact', path: '/contact' }
]
</script>

<template>
  <header class="header">
    <div class="container header-content">
      <NuxtLink to="/" class="logo">
        Code<span class="highlight">3v</span>
      </NuxtLink>
      
      <nav class="nav">
        <ul>
          <li v-for="link in navLinks" :key="link.name">
            <NuxtLink :to="link.path">{{ link.name }}</NuxtLink>
          </li>
        </ul>
      </nav>
      
      <div class="header-actions">
        <NuxtLink to="/contact" class="btn btn-sm">Get Started</NuxtLink>
        <ThemeToggle />
      </div>
    </div>
  </header>
</template>

<style scoped>
.header-actions {
  display: flex;
  align-items: center;
}

.header {
  height: var(--header-height);
  background-color: var(--header-bg);
  backdrop-filter: blur(20px);
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  border-bottom: 1px solid var(--border-light);
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 100%;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.05em;
  text-decoration: none;
}

.highlight {
  color: var(--text-secondary); /* B&W Theme */
}

.nav ul {
  display: flex;
  gap: 32px;
}

.nav a {
  color: var(--text-secondary);
  font-size: 0.95rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-size: 0.8rem;
}

.nav a:hover, .nav a.router-link-active {
  color: var(--text-primary);
}

.btn-sm {
  padding: 8px 24px;
  font-size: 0.8rem;
}
</style>
