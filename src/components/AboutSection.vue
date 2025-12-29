<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Stat {
  number: string;
  label: string;
  value?: number;
}

interface AnimatedStat {
  value: number;
  animated: boolean;
}

const stats = ref<Stat[]>([
  { number: '50+', label: 'Projects Completed', value: 50 },
  { number: '98%', label: 'Client Satisfaction', value: 98 },
  { number: '24/7', label: 'Support Available', value: 100 },
  { number: '15+', label: 'Countries Served', value: 15 }
])

const animatedStats = ref<AnimatedStat[]>(stats.value.map(() => ({ value: 0, animated: false })))

onMounted(() => {
  // Add animation for stats when they come into view
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in')
        
        // Animate stats
        const statElements = entry.target.querySelectorAll('.stat-number')
        statElements.forEach((el, index) => {
          const stat = stats.value[index]
          const animatedStat = animatedStats.value[index]
          
          if (stat && animatedStat && !animatedStat.animated) {
            animatedStat.animated = true
            // Extract numeric value from the string
            const numberStr = stat.number
            let numericValue = 0
            
            if (numberStr.includes('+')) {
              numericValue = parseInt(numberStr) || stat.value || 0
            } else if (numberStr.includes('%')) {
              numericValue = parseInt(numberStr) || stat.value || 0
            } else if (numberStr.includes('/')) {
              // For "24/7", we'll animate to 100 to show it's always available
              numericValue = stat.value || 100
            } else {
              numericValue = parseInt(numberStr) || stat.value || 0
            }
            
            animateCounter(el, numericValue, 1500)
          }
        })
      }
    })
  }, { threshold: 0.2 })

  document.querySelectorAll('.about-section').forEach(section => {
    observer.observe(section)
  })
})

const animateCounter = (element: Element, target: number, duration: number) => {
  let start = 0
  const increment = target / (duration / 16) // 60fps
  
  const updateCounter = () => {
    start += increment
    if (start >= target) {
      const originalStat = stats.value.find(s => s.value === target)
      element.textContent = originalStat?.number || `${target}+`
      return
    }
    element.textContent = `${Math.floor(start)}${target <= 100 ? '%' : '+'}`
    requestAnimationFrame(updateCounter)
  }
  
  requestAnimationFrame(updateCounter)
}
</script>

<template>
  <section id="about" class="about-section">
    <!-- 3D Background -->
    <div class="about-bg">
      <div class="floating-geometry geometry-1 parallax-layer"></div>
      <div class="floating-geometry geometry-2 parallax-layer"></div>
      <div class="floating-geometry geometry-3 parallax-layer"></div>
    </div>
    
    <div class="container">
      <!-- Animated title -->
      <div class="section-header">
        <div class="title-decoration">
          <div class="line"></div>
          <div class="dot"></div>
          <div class="line"></div>
        </div>
        <h2 class="section-title">
          <span class="title-text">About</span>
          <span class="title-highlight">Denson Tech</span>
        </h2>
        <p class="section-subtitle">
          Pioneering digital innovation from the heart of Africa
        </p>
      </div>
      
      <div class="about-content">
        <!-- 3D Company info card -->
        <div class="company-card">
          <div class="card-3d">
            <div class="card-face card-front">
              <div class="card-content">
                <div class="company-logo">DT</div>
                <h3 class="company-name">Denson Technology</h3>
                <div class="company-tagline">
                  <span class="tagline-icon">🚀</span>
                  <span>Innovating the Future</span>
                </div>
                
                <div class="company-info">
                  <div class="info-item">
                    <span class="info-label">Founded</span>
                    <span class="info-value">2024</span>
                  </div>
                  <div class="info-item">
                    <span class="info-label">Location</span>
                    <span class="info-value">
                      <span class="location-icon">📍</span>
                      Accra, Ghana
                    </span>
                  </div>
                  <div class="info-item">
                    <span class="info-label">Focus</span>
                    <span class="info-value">Mobile & Digital Solutions</span>
                  </div>
                  <div class="info-item">
                    <span class="info-label">Expertise</span>
                    <span class="info-value">Android, iOS, Web</span>
                  </div>
                </div>
                
                <div class="company-mission">
                  <h4>Our Mission</h4>
                  <p>
                    To empower businesses with cutting-edge digital solutions that drive growth, 
                    enhance efficiency, and create meaningful impact in today's digital landscape.
                  </p>
                </div>
              </div>
            </div>
            
            <div class="card-face card-back">
              <div class="card-content">
                <h4>Why Choose Us</h4>
                <ul class="advantages-list">
                  <li>
                    <span class="advantage-icon">✨</span>
                    <span class="advantage-text">Innovative Solutions</span>
                  </li>
                  <li>
                    <span class="advantage-icon">⚡</span>
                    <span class="advantage-text">Fast Delivery</span>
                  </li>
                  <li>
                    <span class="advantage-icon">🎯</span>
                    <span class="advantage-text">Precision Focus</span>
                  </li>
                  <li>
                    <span class="advantage-icon">🛡️</span>
                    <span class="advantage-text">Reliable Support</span>
                  </li>
                </ul>
                
                <div class="tech-stack">
                  <h4>Tech Stack</h4>
                  <div class="tech-tags">
                    <span class="tech-tag">Vue.js</span>
                    <span class="tech-tag">React</span>
                    <span class="tech-tag">Flutter</span>
                    <span class="tech-tag">Node.js</span>
                    <span class="tech-tag">AWS</span>
                    <span class="tech-tag">MongoDB</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="card-glow"></div>
        </div>
        
        <!-- Stats section -->
        <div class="about-stats">
          <div class="stats-grid">
            <div 
              v-for="(stat, index) in stats" 
              :key="index"
              class="stat-card"
              :class="`stat-${index + 1}`"
            >
              <div class="stat-circle">
                <div class="stat-number">{{ stat.number }}</div>
                <svg class="stat-ring" viewBox="0 0 100 100">
                  <circle class="ring-bg" cx="50" cy="50" r="45" />
                  <circle class="ring-progress" cx="50" cy="50" r="45" 
                          :style="{
                            strokeDasharray: '283',
                            strokeDashoffset: '283'
                          }" />
                </svg>
              </div>
              <div class="stat-label">{{ stat.label }}</div>
              <div class="stat-description">
                <span class="stat-icon">✓</span>
                <span>Excellence in delivery</span>
              </div>
            </div>
          </div>
          
          <!-- Timeline -->
          <div class="timeline">
            <h4>Our Journey</h4>
            <div class="timeline-track">
              <div class="timeline-item">
                <div class="timeline-dot">
                  <div class="dot-glow"></div>
                </div>
                <div class="timeline-content">
                  <div class="timeline-year">2024</div>
                  <div class="timeline-title">Company Founded</div>
                  <div class="timeline-description">
                    Established in Accra with a vision for digital innovation
                  </div>
                </div>
              </div>
              <div class="timeline-item">
                <div class="timeline-dot">
                  <div class="dot-glow"></div>
                </div>
                <div class="timeline-content">
                  <div class="timeline-year">2024</div>
                  <div class="timeline-title">First Projects</div>
                  <div class="timeline-description">
                    Successfully delivered 10+ projects across Africa
                  </div>
                </div>
              </div>
              <div class="timeline-item">
                <div class="timeline-dot">
                  <div class="dot-glow"></div>
                </div>
                <div class="timeline-content">
                  <div class="timeline-year">Present</div>
                  <div class="timeline-title">Global Expansion</div>
                  <div class="timeline-description">
                    Serving clients across 15+ countries worldwide
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Your existing CSS styles remain exactly the same */
.about-section {
  padding: 8rem 2rem;
  position: relative;
  background: linear-gradient(to bottom, #0f0f1a 0%, var(--dark-bg) 100%);
  overflow: hidden;
}

.about-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.floating-geometry {
  position: absolute;
  border: 1px solid rgba(255, 255, 255, 0.05);
  animation: floatGeometry 20s ease-in-out infinite;
}

.geometry-1 {
  width: 150px;
  height: 150px;
  top: 10%;
  left: 5%;
  background: linear-gradient(45deg, transparent 49%, rgba(102, 126, 234, 0.1) 50%, transparent 51%);
  transform: rotate(45deg);
}

.geometry-2 {
  width: 100px;
  height: 100px;
  bottom: 20%;
  right: 10%;
  background: linear-gradient(45deg, transparent 49%, rgba(245, 87, 108, 0.1) 50%, transparent 51%);
  clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
  animation-delay: -5s;
}

.geometry-3 {
  width: 120px;
  height: 120px;
  top: 40%;
  right: 15%;
  border-radius: 50%;
  background: radial-gradient(circle at 30% 30%, rgba(79, 172, 254, 0.1), transparent 70%);
  animation-delay: -10s;
}

@keyframes floatGeometry {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  25% { transform: translate(20px, -20px) rotate(90deg); }
  50% { transform: translate(-15px, 15px) rotate(180deg); }
  75% { transform: translate(10px, 10px) rotate(270deg); }
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

.section-header {
  text-align: center;
  margin-bottom: 5rem;
}

.title-decoration {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.line {
  width: 60px;
  height: 2px;
  background: var(--accent-gradient);
  border-radius: 2px;
}

.dot {
  width: 10px;
  height: 10px;
  background: var(--accent-gradient);
  border-radius: 50%;
  animation: pulseDot 2s ease-in-out infinite;
}

@keyframes pulseDot {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.5); opacity: 0.5; }
}

.section-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.title-text {
  display: block;
  color: var(--text-primary);
}

.title-highlight {
  display: block;
  background: var(--accent-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  position: relative;
}

.title-highlight::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 4px;
  background: var(--accent-gradient);
  border-radius: 2px;
  filter: blur(10px);
}

.section-subtitle {
  font-size: 1.2rem;
  color: var(--text-secondary);
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.6;
}

.about-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
}

.company-card {
  position: relative;
  perspective: 1000px;
}

.card-3d {
  position: relative;
  height: 750px; 
  transform-style: preserve-3d;
  transform: perspective(1000px) rotateY(0deg);
  transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
}

.company-card:hover .card-3d {
  transform: perspective(1000px) rotateY(180deg);
}

.card-face {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 25px;
  overflow: hidden;
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  padding: 3rem;
}

.card-front {
  transform: rotateY(0deg);
}

.card-back {
  transform: rotateY(180deg);
  background: linear-gradient(135deg, 
    rgba(102, 126, 234, 0.05) 0%,
    rgba(10, 10, 15, 0.95) 100%);
}

.card-content {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden; /* Add this to prevent content overflow */
}

.company-logo {
  width: 80px;
  height: 80px;
  background: var(--primary-gradient);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  font-weight: 800;
  margin-bottom: 1.5rem; /* Reduced from 2rem */
  color: white;
  flex-shrink: 0; /* Prevent shrinking */
}

.company-name {
  font-size: 1.8rem; /* Slightly smaller */
  font-weight: 700;
  margin-bottom: 0.8rem; /* Reduced from 1rem */
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  flex-shrink: 0; /* Prevent shrinking */
}

.company-tagline {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1.5rem; /* Reduced from 2rem */
  color: var(--text-secondary);
  font-size: 1rem; /* Slightly smaller */
  flex-shrink: 0; /* Prevent shrinking */
}

.company-info {
  margin-bottom: 1.5rem; /* Reduced from 2rem */
  background: rgba(255, 255, 255, 0.03);
  border-radius: 15px;
  padding: 1.2rem; /* Reduced from 1.5rem */
  border: 1px solid rgba(255, 255, 255, 0.05);
  flex-shrink: 0; /* Prevent shrinking */
}

.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.6rem 0; /* Reduced from 0.8rem */
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.company-mission {
  margin-top: auto; /* This pushes it to the bottom */
  padding: 1.2rem; /* Reduced from 1.5rem */
  background: rgba(102, 126, 234, 0.1);
  border-radius: 15px;
  border-left: 4px solid var(--accent-gradient);
  flex-shrink: 0; /* Prevent shrinking */
  min-height: 120px; /* Ensure minimum height */
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.company-mission h4 {
  font-size: 1.2rem; /* Slightly smaller */
  margin-bottom: 0.6rem; /* Reduced from 0.8rem */
  color: var(--text-primary);
  flex-shrink: 0; /* Prevent shrinking */
}

.company-mission p {
  color: var(--text-secondary);
  line-height: 1.5; /* Reduced from 1.6 */
  font-size: 0.95rem; /* Slightly smaller */
  margin: 0; /* Remove default margins */
  flex: 1; /* Allow paragraph to take available space */
  overflow-y: auto; /* Add scroll if content overflows */
  max-height: 100px; /* Limit max height */
}

.info-item:last-child {
  border-bottom: none;
}

.info-label {
  color: var(--text-secondary);
  font-size: 0.9rem;
}

.info-value {
  color: var(--text-primary);
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.location-icon {
  font-size: 1rem;
}

.company-mission {
  margin-top: auto;
  padding: 1.5rem;
  background: rgba(102, 126, 234, 0.1);
  border-radius: 15px;
  border-left: 4px solid var(--accent-gradient);
}

.company-mission h4 {
  font-size: 1.3rem;
  margin-bottom: 0.8rem;
  color: var(--text-primary);
}

.company-mission p {
  color: var(--text-secondary);
  line-height: 1.6;
}

.advantages-list {
  list-style: none;
  margin-bottom: 2rem;
}

.advantages-list li {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  margin-bottom: 0.8rem;
  transition: all 0.3s ease;
}

.advantages-list li:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(10px);
}

.advantage-icon {
  font-size: 1.5rem;
}

.advantage-text {
  color: var(--text-primary);
  font-weight: 500;
}

.tech-stack h4 {
  font-size: 1.3rem;
  margin-bottom: 1rem;
  color: var(--text-primary);
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tech-tag {
  padding: 0.5rem 1rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 50px;
  font-size: 0.85rem;
  color: var(--text-secondary);
  transition: all 0.3s ease;
}

.tech-tag:hover {
  background: rgba(102, 126, 234, 0.2);
  color: var(--text-primary);
  transform: translateY(-2px);
}

.card-glow {
  position: absolute;
  top: 20px;
  left: 20px;
  right: 20px;
  bottom: 20px;
  background: var(--primary-gradient);
  border-radius: 15px;
  filter: blur(30px);
  opacity: 0.1;
  z-index: -1;
  transition: opacity 0.3s ease;
}

.company-card:hover .card-glow {
  opacity: 0.2;
}

.about-stats {
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
}

.stat-card {
  padding: 2rem;
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  text-align: center;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.stat-card:hover {
  transform: translateY(-10px);
  border-color: rgba(255, 255, 255, 0.2);
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background: var(--primary-gradient);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.3s ease;
}

.stat-card:hover::before {
  transform: scaleX(1);
}

.stat-circle {
  position: relative;
  width: 100px;
  height: 100px;
  margin: 0 auto 1.5rem;
}

.stat-number {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 2.2rem;
  font-weight: 800;
  color: var(--text-primary);
  z-index: 2;
}

.stat-ring {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}

.ring-bg {
  fill: none;
  stroke: rgba(255, 255, 255, 0.1);
  stroke-width: 8;
}

.ring-progress {
  fill: none;
  stroke: var(--primary-gradient);
  stroke-width: 8;
  stroke-linecap: round;
  stroke-dasharray: 283;
  stroke-dashoffset: 283;
  animation: ringFill 2s ease-out forwards;
  animation-delay: 0.5s;
}

@keyframes ringFill {
  to {
    stroke-dashoffset: 70;
  }
}

.stat-label {
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.stat-description {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.stat-icon {
  color: #00ff88;
  font-weight: bold;
}

.timeline {
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 2rem;
}

.timeline h4 {
  font-size: 1.5rem;
  margin-bottom: 2rem;
  color: var(--text-primary);
  text-align: center;
}

.timeline-track {
  position: relative;
  padding-left: 30px;
}

.timeline-track::before {
  content: '';
  position: absolute;
  left: 19px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(to bottom, 
    rgba(102, 126, 234, 0.3),
    rgba(245, 87, 108, 0.3));
}

.timeline-item {
  position: relative;
  margin-bottom: 2rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.timeline-item:last-child {
  margin-bottom: 0;
  padding-bottom: 0;
  border-bottom: none;
}

.timeline-dot {
  position: absolute;
  left: -30px;
  top: 0;
  width: 40px;
  height: 40px;
  background: var(--card-bg);
  border: 2px solid var(--primary-gradient);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
}

.timeline-dot::before {
  content: '';
  width: 10px;
  height: 10px;
  background: var(--primary-gradient);
  border-radius: 50%;
}

.dot-glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: var(--primary-gradient);
  border-radius: 50%;
  filter: blur(10px);
  opacity: 0.3;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.3; }
  50% { transform: scale(1.2); opacity: 0.1; }
}

.timeline-content {
  margin-left: 1rem;
}

.timeline-year {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 0.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.timeline-year::before {
  content: '📅';
  font-size: 1rem;
}

.timeline-title {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.timeline-description {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.5;
}

@media (max-width: 1024px) {
  .about-content {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
  
  .card-3d {
    height: 600px;
  }
  
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .about-section {
    padding: 5rem 1rem;
  }
  
  .section-title {
    font-size: 2.2rem;
  }
  
  .card-3d {
    height: 550px;
    padding: 2rem;
  }
  
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .timeline-track {
    padding-left: 20px;
  }
  
  .timeline-track::before {
    left: 9px;
  }
  
  .timeline-dot {
    left: -20px;
    width: 30px;
    height: 30px;
  }
}
</style>