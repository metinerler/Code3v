<template>
  <section id="about" class="about">
    <div class="container">
      <div class="about-grid">
        <div class="about-content">
          <h2>About Code3v</h2>
          <p class="mission">
            We are architects of the digital future, bridging the gap between complex algorithms and seamless user experiences.
          </p>
          <p>
            Founded by a team of elite engineers, Code3v is dedicated to providing specialized software solutions for the high-stakes worlds of Cryptocurrency and Tourism. We understand that in these industries, precision, security, and speed are not just features—they are necessities.
          </p>
          <div class="stats">
            <div class="stat-item">
              <span class="stat-number">5+</span>
              <span class="stat-label">Years Exp</span>
            </div>
            <div class="stat-item">
              <span class="stat-number">50+</span>
              <span class="stat-label">Projects</span>
            </div>
          </div>
        </div>
        
        <!-- Restoring the visual card but in B/W style -->
        <div class="about-visual">
          <div class="visual-card">
            <div class="card-inner">
              <div class="code-block">
                <span>class Code3v {</span>
                <span>  constructor() {</span>
                <span>    this.quality = "Premium";</span>
                <span>    this.security = "Max";</span>
                <span>  }</span>
                <span>}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="team">
    <div class="container">
      <h2>Leadership</h2>
      <div class="team-grid">
        <div class="team-member">
          <h3>Alex V.</h3>
          <span class="role">CTO & Founder</span>
          <p>Ex-Google engineer with 10+ years in distributed systems.</p>
        </div>
        <div class="team-member">
          <h3>Sarah K.</h3>
          <span class="role">Head of Product</span>
          <p>Product strategist specializing in fintech UX.</p>
        </div>
        <div class="team-member">
          <h3>James L.</h3>
          <span class="role">Lead Architect</span>
          <p>Blockchain security expert and core contributor to key protocols.</p>
        </div>
      </div>
    </div>
  </section>

  <section class="milestones">
    <div class="container">
      <h2>Milestones</h2>
      <div class="timeline">
        <div class="timeline-item">
          <span class="year">2020</span>
          <p>Founded with a focus on high-performance crypto trading engines.</p>
        </div>
        <div class="timeline-item">
          <span class="year">2022</span>
          <p>Expanded into Tourism Tech, launching our first GDS aggregator.</p>
        </div>
        <div class="timeline-item">
          <span class="year">2024</span>
          <p>Reached $500M+ in processed transaction volume across all platforms.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* ... existing styles ... */
.about {
  padding: 100px 0;
  background-color: var(--bg-primary);
}
/* ... existing styles ... */

.team {
  padding: 100px 0;
  background-color: var(--bg-secondary);
}

.team h2, .milestones h2 {
  font-size: 2rem;
  color: var(--text-primary);
  margin-bottom: 40px;
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
}

.team-member h3 {
  font-size: 1.25rem;
  margin-bottom: 4px;
  color: var(--text-primary);
}

.role {
  display: block;
  font-size: 0.9rem;
  color: var(--text-tertiary);
  text-transform: uppercase;
  margin-bottom: 16px;
  letter-spacing: 1px;
}

.team-member p {
  color: var(--text-secondary);
}

.milestones {
  padding: 100px 0;
  background-color: var(--bg-primary);
  border-top: 1px solid var(--border-light);
}

.timeline {
  border-left: 2px solid var(--border-color);
  padding-left: 40px;
}

.timeline-item {
  margin-bottom: 40px;
  position: relative;
}

.timeline-item::before {
  content: "";
  position: absolute;
  left: -49px;
  top: 5px;
  width: 16px;
  height: 16px;
  background-color: var(--bg-primary);
  border: 2px solid var(--text-primary);
  border-radius: 50%;
}

.year {
  display: block;
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 8px;
}

.timeline-item p {
  color: var(--text-secondary);
  max-width: 500px;
}
/* Merging new styles with existing */

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.about-content h2 {
  font-size: 2.5rem;
  color: var(--text-primary);
  margin-bottom: 24px;
}

.mission {
  font-size: 1.25rem;
  color: var(--text-primary);
  font-weight: 500;
  margin-bottom: 24px;
  border-left: 4px solid var(--text-primary);
  padding-left: 20px;
}

.about-content p {
  color: var(--text-secondary);
  margin-bottom: 32px;
}

.stats {
  display: flex;
  gap: 40px;
}

.stat-number {
  display: block;
  font-size: 2rem;
  font-weight: 700;
  color: var(--text-primary);
}

.stat-label {
  font-size: 0.9rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Visual Card Styles - B/W Adaptation */
.visual-card {
  background: var(--bg-tertiary); /* Dark gray background */
  padding: 40px;
  position: relative;
  border: 1px solid var(--border-color);
  box-shadow: 20px 20px 0 var(--border-light);
}

.code-block {
  font-family: 'Courier New', Courier, monospace; /* Monospace for code */
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 1.1rem;
  color: var(--text-secondary);
}

.code-block span:nth-child(1),
.code-block span:nth-child(6) {
  color: var(--text-primary); /* Use white for keywords instead of pink */
  font-weight: bold;
}

.code-block span:nth-child(3),
.code-block span:nth-child(4) {
  padding-left: 20px;
}

@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .visual-card {
    display: none; /* Hide visual on small screens if needed, or stack it */
  }
}
</style>
