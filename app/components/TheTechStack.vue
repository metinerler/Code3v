<script setup lang="ts">
const techs = [
  'AWS', 'Node.js', 'Nuxt', 'Vue', 'React', 'Python', 'Go', 'Docker', 'Kubernetes', 'PostgreSQL'
]
</script>

<template>
  <section class="tech-stack">
    <div class="container">
      <div class="stack-header">
        <h2>Powered by Modern Tech</h2>
        <p>Built on the most reliable and scalable technologies.</p>
      </div>
      
      <div class="marquee-wrapper">
        <div class="marquee-content">
          <span v-for="(tech, i) in techs" :key="i" class="tech-item">{{ tech }}</span>
          <!-- Duplicate for seamless loop -->
          <span v-for="(tech, i) in techs" :key="`dup-${i}`" class="tech-item">{{ tech }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.tech-stack {
  padding: 100px 0;
  overflow: hidden;
  background-color: var(--bg-secondary);
}

.stack-header {
  text-align: center;
  margin-bottom: 60px;
}

.stack-header h2 {
  font-size: 2rem;
  color: var(--text-primary);
  margin-bottom: 16px;
}

.stack-header p {
  color: var(--text-secondary);
}

.marquee-wrapper {
  width: 100%;
  overflow: hidden;
  position: relative;
}

.marquee-wrapper::before,
.marquee-wrapper::after {
  content: "";
  position: absolute;
  top: 0;
  width: 150px;
  height: 100%;
  z-index: 2;
  pointer-events: none;
}

.marquee-wrapper::before {
  left: 0;
  background: linear-gradient(to right, var(--bg-secondary), transparent);
}

.marquee-wrapper::after {
  right: 0;
  background: linear-gradient(to left, var(--bg-secondary), transparent);
}

.marquee-content {
  display: flex;
  gap: 60px;
  animation: scroll 30s linear infinite;
  width: max-content;
}

.tech-item {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--text-secondary);
  opacity: 0.7;
  white-space: nowrap;
}

@keyframes scroll {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
</style>
