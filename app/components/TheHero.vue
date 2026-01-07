<template>
  <section class="hero">
    <div class="hero-bg"></div>
    <!-- Add a specific pattern layer that can be colored via CSS -->
    <div class="hero-pattern"></div>
    <div class="container hero-content">
      <h1 class="hero-title">
        The Future of <span class="highlight">Software</span>
      </h1>
      <p class="hero-subtitle">
        Specialized engineering for the Cryptocurrency and Tourism industries. 
        We build robust, secure, and scalable high-performance systems.
      </p>
      <div class="hero-actions">
        <NuxtLink to="/services" class="btn">Explore Solutions</NuxtLink>
        <NuxtLink to="/contact" class="btn btn-outline">Contact Us</NuxtLink>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  height: 90vh;
  min-height: 600px;
  display: flex;
  align-items: center;
  overflow: hidden;
  background-color: var(--bg-primary);
  color: var(--text-primary);
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  /* Use the variables for the overlay gradient */
  background-image: linear-gradient(var(--hero-overlay-start), var(--hero-overlay-end));
  z-index: 1;
}

.hero-pattern {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  opacity: 0.1;
  background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23888888' fill-opacity='0.4'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 900px;
}

.hero-title {
  color: var(--text-primary);
  margin-bottom: 24px;
}

.highlight {
  color: var(--text-secondary);
}

.hero-subtitle {
  font-size: 1.5rem;
  color: var(--text-secondary);
  margin-bottom: 40px;
  max-width: 600px;
}

.hero-actions {
  display: flex;
  gap: 16px;
}

.btn-outline {
  border-color: var(--text-secondary);
  color: var(--text-secondary);
}

.btn-outline:hover {
  border-color: var(--text-primary);
  color: var(--text-primary);
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 3rem;
  }
}
</style>
