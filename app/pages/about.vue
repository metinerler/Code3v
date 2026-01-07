<template>
  <div class="page-about">
    <section class="page-header">
      <div class="container">
        <h1>About Us</h1>
        <p class="lead">Architecting the digital infrastructure of tomorrow.</p>
      </div>
    </section>
    
    <TheAbout />
    
    <section class="manifesto">
      <div class="container">
        <div class="manifesto-content">
          <h2>The Code3v Philosophy</h2>
          <div class="manifesto-grid">
            <div class="item">
              <h4>Precision</h4>
              <p>Code is law. We write robust, error-free systems.</p>
            </div>
            <div class="item">
              <h4>Security</h4>
              <p>Zero trust. Max protection. Your data is sacred.</p>
            </div>
            <div class="item">
              <h4>Speed</h4>
              <p>Performance optimization at every layer.</p>
            </div>
          </div>
        </div>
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

.manifesto {
  padding: 120px 0;
}

.manifesto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 60px;
  margin-top: 60px;
}

.item h4 {
  font-size: 1.25rem;
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 16px;
  margin-bottom: 16px;
}
</style>
