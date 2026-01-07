<script setup lang="ts">
const services = [
  {
    title: 'Crypto & Blockchain',
    description: 'Secure exchanges, wallet integration, and smart contract auditing. We deliver institutional-grade fintech solutions.',
    icon: '01',
    features: ['Exchange Platforms', 'Smart Contracts', 'DeFi Solutions'],
    path: '/services/crypto'
  },
  {
    title: 'Tourism Tech',
    description: 'Next-gen booking engines and agency management systems. Streamline operations with our custom travel software.',
    icon: '02',
    features: ['Booking Engines', 'Agency CRM', 'API Integrations'],
    path: '/services/tourism'
  }
]
</script>

<template>
  <section id="services" class="services">
    <div class="container">      
      <div class="services-grid">
        <div v-for="service in services" :key="service.title" class="service-card">
          <div class="service-icon">{{ service.icon }}</div>
          <h3>{{ service.title }}</h3>
          <p>{{ service.description }}</p>
          <ul class="service-features">
            <li v-for="feature in service.features" :key="feature">{{ feature }}</li>
          </ul>
          <div class="card-action">
            <NuxtLink :to="service.path" class="link-arrow">View Details</NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services {
  padding: 80px 0;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 40px;
}

.service-card {
  background: var(--bg-tertiary);
  border: 1px solid var(--border-color);
  padding: 60px;
  transition: all 0.3s ease;
}

.service-card:hover {
  border-color: var(--text-primary);
}

.service-icon {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-secondary);
  margin-bottom: 30px;
  border: 1px solid var(--border-color);
  display: inline-block;
  padding: 10px 15px;
}

.service-card h3 {
  font-size: 2rem;
  color: var(--text-primary);
  margin-bottom: 20px;
}

.service-card p {
  color: var(--text-gray);
  margin-bottom: 40px;
  font-size: 1rem;
  line-height: 1.8;
}

.service-features {
  border-top: 1px solid var(--border-color);
  padding-top: 30px;
}

.service-features li {
  color: var(--text-secondary);
  font-size: 0.95rem;
  margin-bottom: 12px;
  position: relative;
  padding-left: 20px;
}

.service-features li::before {
  content: "—";
  color: var(--text-tertiary);
  position: absolute;
  left: 0;
}

.card-action {
  margin-top: 40px;
}

.link-arrow {
  font-size: 0.9rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-primary);
  border-bottom: 1px solid transparent;
  text-decoration: none;
}

.link-arrow:hover {
  border-bottom-color: var(--text-primary);
}
</style>
