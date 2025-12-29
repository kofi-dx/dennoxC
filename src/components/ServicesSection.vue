<script setup lang="ts">
import { ref, onMounted } from 'vue'

const services = ref([
  {
    id: 1,
    icon: '🌐',
    title: 'Website Development',
    description: 'Custom websites, e-commerce platforms, and web applications with cutting-edge technologies.',
    features: ['Vue/React', 'Responsive Design', 'SEO Optimized', 'Fast Loading'],
    color: '#667eea'
  },
  {
    id: 2,
    icon: '📱',
    title: 'Mobile App Development',
    description: 'Native Android & iOS applications, cross-platform solutions using Flutter and React Native.',
    features: ['iOS/Android', 'Cross-platform', 'App Store Ready', 'Push Notifications'],
    color: '#f5576c'
  },
  {
    id: 3,
    icon: '💻',
    title: 'Custom Applications',
    description: 'Desktop applications, enterprise solutions, and specialized software for unique requirements.',
    features: ['Desktop Apps', 'Enterprise Solutions', 'Custom Software', 'Integration'],
    color: '#4facfe'
  },
  {
    id: 4,
    icon: '🔗',
    title: 'Backend Integration',
    description: 'API development, database design, cloud services, and third-party integrations.',
    features: ['API Development', 'Database Design', 'Cloud Services', 'Third-party APIs'],
    color: '#00f2fe'
  }
])

const activeCard = ref<number | null>(null)

onMounted(() => {
  // Add intersection observer for scroll animations
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in')
      }
    })
  }, { threshold: 0.1 })

  document.querySelectorAll('.service-card-3d').forEach(card => {
    observer.observe(card)
  })
})

const handleCardHover = (id: number) => {
  activeCard.value = id
}

const handleCardLeave = () => {
  activeCard.value = null
}
</script>

<template>
  <section id="services" class="services-3d">
    <div class="services-container">
      <!-- Animated title -->
      <div class="section-header">
        <div class="title-decoration">
          <div class="line"></div>
          <div class="dot"></div>
          <div class="line"></div>
        </div>
        <h2 class="section-title">
          <span class="title-text">Our Digital</span>
          <span class="title-highlight">Services</span>
        </h2>
        <p class="section-subtitle">
          Transforming ideas into powerful digital solutions that drive business growth
        </p>
      </div>
      
      <!-- 3D Services Grid -->
      <div class="services-grid-3d">
        <div 
          v-for="service in services"
          :key="service.id"
          class="service-card-3d"
          :class="{ active: activeCard === service.id }"
          @mouseenter="handleCardHover(service.id)"
          @mouseleave="handleCardLeave"
          :style="{ '--card-color': service.color }"
        >
          <!-- Card faces -->
          <div class="card-face card-front">
            <div class="card-content">
              <div class="card-icon" v-html="service.icon"></div>
              <h3 class="card-title">{{ service.title }}</h3>
              <p class="card-description">{{ service.description }}</p>
              <div class="card-arrow">
                <span class="arrow-icon">→</span>
              </div>
            </div>
          </div>
          
          <div class="card-face card-back">
            <div class="card-content">
              <h4 class="features-title">Features</h4>
              <ul class="features-list">
                <li v-for="(feature, index) in service.features" :key="index">
                  <span class="feature-check">✓</span>
                  {{ feature }}
                </li>
              </ul>
              <button class="card-cta">
                <span>Learn More</span>
                <div class="cta-glow"></div>
              </button>
            </div>
          </div>
          
          <div class="card-glow"></div>
          <div class="card-shine"></div>
        </div>
      </div>
      
      <!-- Floating particles -->
      <div class="floating-particles">
        <div class="particle" v-for="n in 20" :key="n"
             :style="{
               left: `${Math.random() * 100}%`,
               top: `${Math.random() * 100}%`,
               animationDelay: `${Math.random() * 5}s`,
               animationDuration: `${3 + Math.random() * 4}s`
             }"></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services-3d {
  padding: 8rem 2rem;
  position: relative;
  background: linear-gradient(to bottom, var(--dark-bg) 0%, #0f0f1a 100%);
  overflow: hidden;
}

.services-container {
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
  background: var(--primary-gradient);
  border-radius: 2px;
}

.dot {
  width: 10px;
  height: 10px;
  background: var(--primary-gradient);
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
  background: var(--primary-gradient);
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
  background: var(--primary-gradient);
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

.services-grid-3d {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2.5rem;
  perspective: 1000px;
}

.service-card-3d {
  position: relative;
  height: 400px;
  transform-style: preserve-3d;
  transform: perspective(1000px) rotateY(0deg) rotateX(0deg);
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  opacity: 0;
  transform: translateY(50px) scale(0.9);
}

.service-card-3d.animate-in {
  animation: cardAppear 0.6s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

@keyframes cardAppear {
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.service-card-3d:hover,
.service-card-3d.active {
  transform: perspective(1000px) rotateY(-10deg) rotateX(5deg) translateY(-20px);
}

.service-card-3d:nth-child(even):hover,
.service-card-3d:nth-child(even).active {
  transform: perspective(1000px) rotateY(10deg) rotateX(5deg) translateY(-20px);
}

.card-face {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 20px;
  overflow: hidden;
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  padding: 2rem;
  transform-style: preserve-3d;
}

.card-front {
  transform: rotateY(0deg);
}

.card-back {
  transform: rotateY(180deg);
  background: linear-gradient(135deg, 
    rgba(var(--card-color-rgb), 0.1) 0%,
    rgba(10, 10, 15, 0.95) 100%);
  border: 1px solid rgba(var(--card-color-rgb), 0.3);
}

.service-card-3d:hover .card-front,
.service-card-3d.active .card-front {
  transform: rotateY(-180deg);
}

.service-card-3d:hover .card-back,
.service-card-3d.active .card-back {
  transform: rotateY(0deg);
}

.card-content {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.card-icon {
  font-size: 3rem;
  margin-bottom: 1.5rem;
  filter: drop-shadow(0 5px 15px rgba(0, 0, 0, 0.3));
}

.card-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: var(--text-primary);
}

.card-description {
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.6;
  margin-bottom: auto;
}

.card-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  margin-top: 1.5rem;
  transition: all 0.3s ease;
}

.arrow-icon {
  font-size: 1.2rem;
  transform: rotate(-45deg);
  transition: transform 0.3s ease;
}

.service-card-3d:hover .card-arrow {
  background: rgba(var(--card-color-rgb), 0.3);
}

.service-card-3d:hover .arrow-icon {
  transform: rotate(0deg);
}

.features-title {
  font-size: 1.3rem;
  font-weight: 600;
  margin-bottom: 1.5rem;
  color: var(--text-primary);
}

.features-list {
  list-style: none;
  margin-bottom: 2rem;
}

.features-list li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 0;
  color: var(--text-secondary);
  font-size: 0.95rem;
}

.feature-check {
  color: var(--card-color);
  font-weight: bold;
}

.card-cta {
  position: relative;
  padding: 0.8rem 1.5rem;
  background: linear-gradient(135deg, 
    rgba(var(--card-color-rgb), 0.3) 0%,
    rgba(var(--card-color-rgb), 0.1) 100%);
  border: 1px solid rgba(var(--card-color-rgb), 0.3);
  border-radius: 50px;
  color: var(--text-primary);
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  margin-top: auto;
}

.card-cta:hover {
  background: linear-gradient(135deg, 
    rgba(var(--card-color-rgb), 0.5) 0%,
    rgba(var(--card-color-rgb), 0.2) 100%);
  transform: translateY(-2px);
}

.cta-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, 
    transparent,
    rgba(255, 255, 255, 0.2),
    transparent);
  transition: left 0.5s ease;
}

.card-cta:hover .cta-glow {
  left: 100%;
}

.card-glow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, 
    rgba(var(--card-color-rgb), 0.2) 0%,
    transparent 100%);
  border-radius: 20px;
  filter: blur(20px);
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: -1;
}

.service-card-3d:hover .card-glow,
.service-card-3d.active .card-glow {
  opacity: 1;
}

.card-shine {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(45deg, 
    transparent 30%,
    rgba(255, 255, 255, 0.05) 50%,
    transparent 70%);
  transform: rotate(45deg);
  animation: shine 3s infinite linear;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.service-card-3d:hover .card-shine {
  opacity: 1;
}

.floating-particles {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.particle {
  position: absolute;
  width: 3px;
  height: 3px;
  background: var(--text-primary);
  border-radius: 50%;
  opacity: 0.1;
  animation: particleFloat 3s ease-in-out infinite;
}

@keyframes particleFloat {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-100px) rotate(180deg); }
}

@media (max-width: 1024px) {
  .section-title {
    font-size: 2.8rem;
  }
  
  .services-grid-3d {
    gap: 2rem;
  }
}

@media (max-width: 768px) {
  .services-3d {
    padding: 5rem 1rem;
  }
  
  .section-title {
    font-size: 2.2rem;
  }
  
  .section-subtitle {
    font-size: 1.1rem;
  }
  
  .services-grid-3d {
    grid-template-columns: 1fr;
    max-width: 400px;
    margin: 0 auto;
  }
  
  .service-card-3d {
    height: 350px;
  }
}

/* Add RGB values for colors in component style */
:root {
  --card-color-1: 102, 126, 234;
  --card-color-2: 245, 87, 108;
  --card-color-3: 79, 172, 254;
  --card-color-4: 0, 242, 254;
}

/* CSS variables for colors */
.service-card-3d:nth-child(1) {
  --card-color: #667eea;
  --card-color-rgb: 102, 126, 234;
}

.service-card-3d:nth-child(2) {
  --card-color: #f5576c;
  --card-color-rgb: 245, 87, 108;
}

.service-card-3d:nth-child(3) {
  --card-color: #4facfe;
  --card-color-rgb: 79, 172, 254;
}

.service-card-3d:nth-child(4) {
  --card-color: #00f2fe;
  --card-color-rgb: 0, 242, 254;
}
</style>