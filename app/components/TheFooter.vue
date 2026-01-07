<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-top">
        <div class="footer-brand">
          <div class="logo">Code<span class="highlight">3v</span></div>
          <p>Premium software solutions for the future of Finance and Travel.</p>
        </div>
        
        <div class="footer-links">
          <div class="link-group">
            <h3>Company</h3>
            <ul>
              <li><a href="#about">About Us</a></li>
              <li><a href="#services">Services</a></li>
              <li><a href="#contact">Contact</a></li>
            </ul>
          </div>
          <div class="link-group">
            <h3>Solutions</h3>
            <ul>
              <li><a href="#">Crypto Exchange</a></li>
              <li><a href="#">Booking Engines</a></li>
              <li><a href="#">Custom Dev</a></li>
            </ul>
          </div>
        </div>
      </div>
      
      <div class="footer-bottom">
        <p>&copy; {{ new Date().getFullYear() }} Code3v. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: var(--bg-secondary);
  padding: 80px 0 30px;
  border-top: 1px solid var(--border-color);
  margin-top: auto;
}

.footer-top {
  display: flex;
  justify-content: space-between;
  margin-bottom: 60px;
}

.footer-brand {
  max-width: 300px;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 16px;
  color: var(--text-primary);
}

.highlight {
  color: var(--accent-primary);
}

.footer-brand p {
  color: var(--text-secondary);
  font-size: 0.95rem;
}

.footer-links {
  display: flex;
  gap: 80px;
}

.link-group h3 {
  color: var(--text-primary);
  font-size: 1.1rem;
  margin-bottom: 20px;
}

.link-group ul {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.link-group a {
  color: var(--text-secondary);
  font-size: 0.9rem;
}

.link-group a:hover {
  color: var(--accent-primary);
}

.footer-bottom {
  text-align: center;
  padding-top: 30px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  color: var(--text-secondary);
  font-size: 0.85rem;
}

@media (max-width: 768px) {
  .footer-top {
    flex-direction: column;
    gap: 40px;
  }
  
  .footer-links {
    flex-wrap: wrap;
    gap: 40px;
  }
}
</style>
