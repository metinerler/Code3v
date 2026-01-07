<template>
  <div class="page-services">
    <section class="page-header">
      <div class="container">
        <h1>Services</h1>
        <p class="lead">Specialized engineering for high-stakes industries.</p>
      </div>
    </section>

    <TheServices />
    
    <section class="cta-section">
      <div class="container text-center">
        <h2>Ready to upgrade your infrastructure?</h2>
        <NuxtLink to="/contact" class="btn">Start a Project</NuxtLink>
      </div>
    </section>
  </div>
</template>

<style scoped>
.page-header {
  padding: 180px 0 100px;
  border-bottom: 1px solid var(--border-color);
}

.lead {
  font-size: 1.5rem;
  max-width: 600px;
  color: var(--text-secondary);
}

.cta-section {
  padding: 160px 0;
  background-color: var(--bg-secondary);
}
</style>
