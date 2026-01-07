<script setup lang="ts">
const steps = [
  {
    num: '01',
    title: 'Discovery',
    desc: 'Deep dive into technical requirements and business goals.'
  },
  {
    num: '02',
    title: 'Architecture',
    desc: 'Designing scalable, secure, and high-performance systems.'
  },
  {
    num: '03',
    title: 'Development',
    desc: 'Agile implementation using industry-standard engineering practices.'
  },
  {
    num: '04',
    title: 'Scale',
    desc: 'deployment, monitoring, and optimization for growth.'
  }
]
</script>

<template>
  <section class="workflow">
    <div class="container">
      <div class="workflow-header">
        <h2>How We Deliver</h2>
        <p>A proven process for enterprise success.</p>
      </div>
      
      <div class="workflow-steps">
        <div v-for="step in steps" :key="step.num" class="step">
          <div class="step-num">{{ step.num }}</div>
          <h3>{{ step.title }}</h3>
          <p>{{ step.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.workflow {
  padding: 120px 0;
  background-color: var(--bg-primary);
  border-bottom: 1px solid var(--border-light);
}

.workflow-header {
  margin-bottom: 80px;
  max-width: 600px;
}

.workflow-header h2 {
  font-size: 2.5rem;
  color: var(--text-primary);
  margin-bottom: 16px;
}

.workflow-header p {
  color: var(--text-secondary);
}

.workflow-steps {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
  counter-reset: step;
}

.step {
  position: relative;
  padding-top: 40px;
  border-top: 1px solid var(--border-color);
}

.step-num {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 24px;
}

.step h3 {
  font-size: 1.5rem;
  color: var(--text-primary);
  margin-bottom: 16px;
}

.step p {
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.6;
}
</style>
