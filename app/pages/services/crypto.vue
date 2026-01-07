<template>
  <div class="page-crypto">
    <section class="page-header">
      <div class="container">
        <span class="sub-label">Industry Solutions</span>
        <h1>Crypto & Fintech</h1>
        <p class="lead">Institutional-grade infrastructure for the decentralized economy.</p>
      </div>
    </section>

    <section class="details-section">
      <div class="container">
        <div class="feature-grid">
          <div class="feature-card">
            <h3>Exchange Platforms</h3>
            <p>High-frequency trading engines capable of millions of TPS. Matching algorithms designed for speed and fairness.</p>
          </div>
          <div class="feature-card">
            <h3>Smart Contracts</h3>
            <p>Audited, gas-optimized Solidity and Rust contracts. DeFi protocols, staking mechanisms, and token standards.</p>
          </div>
          <div class="feature-card">
            <h3>Wallet Integration</h3>
            <p>Multi-chain non-custodial wallet solutions. Seamless integration with hardware security modules (HSM) for institutional custody.</p>
          </div>
          <div class="feature-card">
            <h3>Security Audits</h3>
            <p>Comprehensive penetration testing and formal verification of blockchain protocols.</p>
          </div>
        </div>
      </div>
    </section>

    <section class="case-study">
      <div class="container">
        <div class="case-content">
          <div class="case-text">
            <h3>Case Study: DefiPrime</h3>
            <p>Built a lending protocol securing $2B+ TVL. Zero hacks, 100% uptime since launch.</p>
            <ul class="micro-stats">
              <li><strong>$2B+</strong> TVL</li>
              <li><strong>0</strong> Exploits</li>
              <li><strong>15ms</strong> Latency</li>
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
