<template>
  <div class="page-tourism">
    <section class="page-header">
      <div class="container">
        <span class="sub-label">Industry Solutions</span>
        <h1>Tourism Tech</h1>
        <p class="lead">Next-generation booking engines and agency management systems.</p>
      </div>
    </section>

    <section class="details-section">
      <div class="container">
        <div class="feature-grid">
          <div class="feature-card">
            <h3>Booking Engines</h3>
            <p>Real-time availability, dynamic pricing, and instant confirmation for flights, hotels, and tours.</p>
          </div>
          <div class="feature-card">
            <h3>Agency CRM</h3>
            <p>Manage customer relationships, itineraries, and invoicing in one unified dashboard.</p>
          </div>
          <div class="feature-card">
            <h3>API Aggregation</h3>
            <p>Unified API connecting GDS (Amadeus, Sabre) and local suppliers into a single standard interface.</p>
          </div>
          <div class="feature-card">
            <h3>B2B Portals</h3>
            <p>White-label solutions for travel agencies to resell inventory to sub-agents.</p>
          </div>
        </div>
      </div>
    </section>
    
    <section class="case-study">
      <div class="container">
        <div class="case-content">
          <div class="case-text">
            <h3>Case Study: GlobeTrek</h3>
            <p>Unified 50+ suppliers into one API, reducing booking time by 80%.</p>
            <ul class="micro-stats">
              <li><strong>2M+</strong> Bookings</li>
              <li><strong>50+</strong> APIs</li>
              <li><strong>80%</strong> Faster</li>
            </ul>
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

.sub-label {
  display: block;
  text-transform: uppercase;
  color: var(--text-tertiary);
  letter-spacing: 2px;
  font-size: 0.85rem;
  margin-bottom: 20px;
}

.lead {
  font-size: 1.5rem;
  max-width: 700px;
  color: var(--text-secondary);
  line-height: 1.4;
}

.details-section {
  padding: 120px 0;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 60px;
}

.feature-card h3 {
  font-size: 1.75rem;
  color: var(--text-primary);
  margin-bottom: 20px;
}

.feature-card p {
  color: var(--text-secondary);
  font-size: 1.1rem;
}

.case-study {
  padding: 100px 0;
  background-color: var(--bg-secondary);
  border-top: 1px solid var(--border-light);
}

.case-text h3 {
  font-size: 2rem;
  margin-bottom: 16px;
}

.case-text p {
  color: var(--text-secondary);
  margin-bottom: 30px;
}

.micro-stats {
  display: flex;
  gap: 40px;
}

.micro-stats li {
  color: var(--text-primary);
}

.micro-stats strong {
  display: block;
  font-size: 1.5rem;
}
</style>
