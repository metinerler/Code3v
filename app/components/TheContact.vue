<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="contact-box">
        <div class="contact-info">
          <h2>Get in Touch</h2>
          <p>Ready to transform your business? Contact our engineering team.</p>
          
          <div class="info-item">
            <strong>Email</strong>
            <span>hello@code3v.com</span>
          </div>
          <div class="info-item">
            <strong>Location</strong>
            <span>Istanbul, TR (HQ)</span>
          </div>
          
          <div class="info-item">
            <strong>Regional Offices</strong>
            <ul class="office-list">
              <li>London, UK</li>
              <li>Dubai, UAE</li>
              <li>Singapore, SG</li>
            </ul>
          </div>
        </div>
        
        <div class="contact-form-wrapper">
          <form class="contact-form" @submit.prevent>
            <div class="form-group">
              <label>Name</label>
              <input type="text" placeholder="John Doe" />
            </div>
            <div class="form-group">
              <label>Email</label>
              <input type="email" placeholder="john@example.com" />
            </div>
            <div class="form-group">
              <label>Message</label>
              <textarea rows="4" placeholder="Tell us about your project..."></textarea>
            </div>
            <button class="btn btn-block">Send Message</button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  padding: 0 0 100px;
}

.contact-box {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
  border: 1px solid var(--border-color);
}

.contact-info {
  padding: 80px;
  background-color: var(--bg-tertiary);
  border-right: 1px solid var(--border-color);
}

.contact-info h2 {
  font-size: 2.5rem;
  margin-bottom: 24px;
  color: var(--text-primary);
}

.contact-info p {
  color: var(--text-secondary);
  margin-bottom: 60px;
}

.info-item {
  margin-bottom: 32px;
}

.info-item strong {
  display: block;
  color: var(--text-tertiary);
  font-size: 0.8rem;
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.info-item span {
  color: var(--text-primary);
  font-size: 1.25rem;
  font-weight: 500;
}

.office-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.office-list li {
  color: var(--text-primary);
  font-size: 1.1rem;
  margin-bottom: 8px;
  position: relative;
  padding-left: 16px;
}

.office-list li::before {
  content: "•";
  position: absolute;
  left: 0;
  color: var(--text-tertiary);
}

.contact-form-wrapper {
  padding: 80px;
  background-color: var(--bg-primary);
}

.form-group {
  margin-bottom: 32px;
}

.form-group label {
  display: block;
  color: var(--text-secondary);
  font-size: 0.9rem;
  margin-bottom: 12px;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 16px;
  background: var(--bg-primary);
  border: 1px solid var(--border-color);
  border-radius: 0;
  color: var(--text-primary);
  font-family: inherit;
  transition: all 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--text-primary);
  background-color: var(--bg-tertiary);
}

.btn-block {
  width: 100%;
}

@media (max-width: 900px) {
  .contact-box {
    grid-template-columns: 1fr;
    border-right: none;
  }
  
  .contact-info {
    border-right: none;
    border-bottom: 1px solid var(--border-color);
  }
  
  .contact-info, .contact-form-wrapper {
    padding: 40px;
  }
}
</style>
