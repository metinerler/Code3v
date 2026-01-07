<template>
  <section class="metrics">
    <div class="container">
      <div class="metrics-grid">
        <div class="metric-item">
          <span class="metric-value">99.99%</span>
          <span class="metric-label">Uptime Guarantees</span>
        </div>
        <div class="metric-item">
          <span class="metric-value">$500M+</span>
          <span class="metric-label">Transaction Volume</span>
        </div>
        <div class="metric-item">
          <span class="metric-value">Global</span>
          <span class="metric-label">Infrastructure</span>
        </div>
        <div class="metric-item">
          <span class="metric-value">24/7</span>
          <span class="metric-label">Enterprise Support</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.metrics {
  padding: 80px 0;
  border-bottom: 1px solid var(--border-light);
  background-color: var(--bg-primary);
}

.metrics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 40px;
  text-align: center;
}

.metric-value {
  display: block;
  font-size: 3rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 8px;
  line-height: 1;
}

.metric-label {
  font-size: 0.9rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
</style>
