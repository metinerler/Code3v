<template>
  <div class="page-home">
    <TheHero />
    <TheMetrics />
    <TheWorkflow />
    <TheTechStack />
    
    <section class="teaser-section">
      <div class="container">
        <div class="teaser-grid">
          <div class="teaser-card">
            <h3>Crypto & Fintech</h3>
            <p>Institutional-grade security for the next web.</p>
            <NuxtLink to="/services/crypto" class="link-arrow">Learn More</NuxtLink>
          </div>
          <div class="teaser-card">
            <h3>Tourism Tech</h3>
            <p>Scalable engines for global travel leaders.</p>
            <NuxtLink to="/services/tourism" class="link-arrow">Learn More</NuxtLink>
          </div>
          <div class="teaser-card">
            <h3>Custom Engineering</h3>
            <p>Tailored solutions for complex requirements.</p>
            <NuxtLink to="/about" class="link-arrow">Who We Are</NuxtLink>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.teaser-section {
  padding: 120px 0;
  border-bottom: 1px solid var(--border-light);
}

.teaser-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1px;
  background-color: var(--border-light);
  border: 1px solid var(--border-light);
}

.teaser-card {
  background-color: var(--bg-primary);
  padding: 60px 40px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  transition: background-color 0.3s ease;
}

.teaser-card:hover {
  background-color: var(--bg-secondary);
}

.teaser-card h3 {
  font-size: 1.5rem;
  margin-bottom: 16px;
  color: var(--text-primary);
}

.link-arrow {
  margin-top: auto;
  font-size: 0.9rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-primary);
  border-bottom: 1px solid transparent;
}

.link-arrow:hover {
  border-bottom-color: var(--text-primary);
}
</style>
