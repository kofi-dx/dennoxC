<script setup lang="ts">
import { onMounted } from 'vue'

onMounted(() => {
  // Add floating animation to hero elements
  const elements = document.querySelectorAll('.float-element')
  elements.forEach((el, index) => {
    const element = el as HTMLElement
    element.style.animationDelay = `${index * 0.2}s`
  })
})
</script>

<template>
  <section id="home" class="hero">
    <!-- 3D Background Elements -->
    <div class="hero-bg">
      <div class="floating-cube parallax-layer"></div>
      <div class="floating-pyramid parallax-layer"></div>
      <div class="floating-sphere parallax-layer"></div>
    </div>
    
    <div class="container">
      <div class="hero-content">
        <!-- Animated badges -->
        <div class="hero-badges">
          <div class="badge float-element">
            <span class="badge-icon">🚀</span>
            <span>Innovative</span>
          </div>
          <div class="badge float-element">
            <span class="badge-icon">⚡</span>
            <span>Fast</span>
          </div>
          <div class="badge float-element">
            <span class="badge-icon">🎯</span>
            <span>Precise</span>
          </div>
        </div>
        
        <!-- Main title with 3D effect -->
        <h1 class="hero-title">
          <span class="title-layer title-3d" data-text="Denson">Denson</span>
          <span class="title-layer title-glow" data-text="Technology">Technology</span>
        </h1>
        
        <!-- Animated subtitle -->
        <div class="hero-subtitle-wrapper">
          <p class="hero-subtitle float-element">
            <span class="highlight">Digital Excellence</span> for the Modern World
          </p>
        </div>
        
        <!-- Description with typewriter effect -->
        <p class="hero-description float-element">
          A premier software development company from <span class="location">Accra, Ghana</span>, 
          crafting cutting-edge digital solutions that transform businesses globally.
        </p>
        
        <!-- 3D Action buttons -->
        <div class="hero-actions">
          <button class="btn btn-3d btn-primary float-element">
            <span class="btn-text">Explore Services</span>
            <div class="btn-glow"></div>
            <div class="btn-shine"></div>
          </button>
          <button class="btn btn-3d btn-secondary float-element">
            <span class="btn-text">View Projects</span>
            <div class="btn-glow"></div>
          </button>
        </div>
        
        <!-- Tech stack showcase -->
        <div class="tech-stack">
          <div class="tech-item float-element">
            <div class="tech-icon">Vue</div>
            <div class="tech-glow"></div>
          </div>
          <div class="tech-item float-element">
            <div class="tech-icon">React</div>
            <div class="tech-glow"></div>
          </div>
          <div class="tech-item float-element">
            <div class="tech-icon">Flutter</div>
            <div class="tech-glow"></div>
          </div>
          <div class="tech-item float-element">
            <div class="tech-icon">Node.js</div>
            <div class="tech-glow"></div>
          </div>
        </div>
      </div>
      
      <!-- 3D Floating device mockup -->
      <div class="hero-visual">
        <div class="device-mockup parallax-layer">
          <div class="device-screen">
            <div class="screen-content">
              <!-- App UI Preview -->
              <div class="app-ui">
                <div class="app-header">
                  <div class="app-title">Denson Dashboard</div>
                  <div class="app-status">Live</div>
                </div>
                
                <div class="app-stats">
                  <div class="stat">
                    <div class="stat-icon">📈</div>
                    <div class="stat-value">98%</div>
                    <div class="stat-label">Uptime</div>
                  </div>
                  <div class="stat">
                    <div class="stat-icon">⚡</div>
                    <div class="stat-value">0.2s</div>
                    <div class="stat-label">Response</div>
                  </div>
                  <div class="stat">
                    <div class="stat-icon">👥</div>
                    <div class="stat-value">1.2K</div>
                    <div class="stat-label">Users</div>
                  </div>
                </div>
                
                <div class="code-preview">
                  <div class="code-line code-line-1">
                    <span class="code-keyword">function</span>
                    <span class="code-function"> buildSolution</span>() {
                  </div>
                  <div class="code-line code-line-2">
                    <span class="code-indent"></span>
                    <span class="code-keyword">return</span>
                    <span class="code-string"> "Innovative Digital"</span>;
                  </div>
                  <div class="code-line code-line-3">
                    <span class="code-indent"></span>
                    <span class="code-comment">// Denson Tech Excellence</span>
                  </div>
                  <div class="code-line code-line-4">
                    }
                  </div>
                </div>
                
                <div class="live-indicator">
                  <div class="pulse-dot"></div>
                  <span class="live-text">Live Deployment</span>
                </div>
              </div>
            </div>
          </div>
          <div class="device-frame"></div>
          <div class="device-reflections">
            <div class="reflection reflection-1"></div>
            <div class="reflection reflection-2"></div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Scroll indicator -->
    <div class="scroll-indicator">
      <div class="mouse">
        <div class="wheel"></div>
      </div>
      <div class="arrow">
        <span></span>
        <span></span>
        <span></span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding: 120px 2rem 5rem;
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
}

.floating-cube,
.floating-pyramid,
.floating-sphere {
  position: absolute;
  border: 2px solid rgba(255, 255, 255, 0.1);
  animation: float3d 20s ease-in-out infinite;
}

.floating-cube {
  width: 100px;
  height: 100px;
  top: 20%;
  left: 10%;
  background: linear-gradient(45deg, transparent 49%, var(--glow-color) 50%, transparent 51%);
  transform: rotate(45deg);
}

.floating-pyramid {
  width: 120px;
  height: 120px;
  bottom: 30%;
  right: 15%;
  background: linear-gradient(45deg, transparent 49%, rgba(247, 87, 108, 0.3) 50%, transparent 51%);
  clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
  animation-delay: -5s;
}

.floating-sphere {
  width: 80px;
  height: 80px;
  top: 60%;
  left: 80%;
  background: radial-gradient(circle at 30% 30%, rgba(79, 172, 254, 0.3), transparent 70%);
  border-radius: 50%;
  animation-delay: -10s;
}

@keyframes float3d {
  0%, 100% { transform: translate(0, 0) rotate(0deg) scale(1); }
  25% { transform: translate(20px, -20px) rotate(90deg) scale(1.1); }
  50% { transform: translate(-15px, 15px) rotate(180deg) scale(0.9); }
  75% { transform: translate(10px, 10px) rotate(270deg) scale(1.05); }
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.hero-content {
  position: relative;
  z-index: 2;
}

.hero-badges {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.6rem 1.2rem;
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 50px;
  backdrop-filter: blur(10px);
  font-size: 0.9rem;
  font-weight: 500;
  animation: float 3s ease-in-out infinite;
}

.badge-icon {
  font-size: 1.2rem;
}

.float-element {
  animation: float 6s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.hero-title {
  margin-bottom: 1.5rem;
  position: relative;
}

.title-layer {
  display: block;
  font-size: 4rem;
  font-weight: 900;
  line-height: 1.1;
  position: relative;
}

.title-3d {
  background: linear-gradient(135deg, #fff 0%, #aaa 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
}

.title-glow {
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  filter: drop-shadow(0 0 30px rgba(102, 126, 234, 0.5));
}

.hero-subtitle-wrapper {
  margin-bottom: 2rem;
}

.hero-subtitle {
  font-size: 1.5rem;
  color: var(--text-secondary);
  font-weight: 300;
}

.highlight {
  color: var(--text-primary);
  font-weight: 600;
  position: relative;
}

.highlight::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background: var(--primary-gradient);
  transform: scaleX(0);
  transform-origin: right;
  transition: transform 0.3s ease;
}

.highlight:hover::after {
  transform: scaleX(1);
  transform-origin: left;
}

.hero-description {
  font-size: 1.1rem;
  color: var(--text-secondary);
  margin-bottom: 3rem;
  max-width: 600px;
  line-height: 1.8;
}

.location {
  color: var(--text-primary);
  font-weight: 600;
  position: relative;
}

.location::before {
  content: '📍';
  margin-right: 0.5rem;
}

.hero-actions {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.btn {
  position: relative;
  padding: 1rem 2.5rem;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  transform-style: preserve-3d;
}

.btn-3d {
  transform: perspective(500px) rotateX(10deg);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3),
              0 0 0 1px rgba(255, 255, 255, 0.1) inset;
}

.btn-3d:hover {
  transform: perspective(500px) rotateX(0deg) translateY(-5px);
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.4),
              0 0 0 1px rgba(255, 255, 255, 0.2) inset;
}

.btn-primary {
  background: var(--primary-gradient);
  color: white;
}

.btn-secondary {
  background: transparent;
  color: var(--text-primary);
  border: 2px solid rgba(255, 255, 255, 0.2);
}

.btn-text {
  position: relative;
  z-index: 2;
}

.btn-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.6s ease;
}

.btn:hover .btn-glow {
  left: 100%;
}

.btn-shine {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(45deg, transparent 30%, rgba(255, 255, 255, 0.1) 50%, transparent 70%);
  transform: rotate(45deg);
  animation: shine 3s infinite linear;
}

@keyframes shine {
  0% { transform: translateX(-100%) rotate(45deg); }
  100% { transform: translateX(100%) rotate(45deg); }
}

.tech-stack {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.tech-item {
  position: relative;
  padding: 0.8rem 1.5rem;
  background: var(--card-bg);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  backdrop-filter: blur(10px);
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
}

.tech-item:hover {
  transform: translateY(-5px);
  border-color: rgba(255, 255, 255, 0.3);
}

.tech-glow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--primary-gradient);
  opacity: 0;
  border-radius: 10px;
  z-index: -1;
  transition: opacity 0.3s ease;
}

.tech-item:hover .tech-glow {
  opacity: 0.3;
}

.hero-visual {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

.device-mockup {
  width: 400px;
  height: 500px;
  position: relative;
  transform-style: preserve-3d;
  transform: perspective(1000px) rotateY(-20deg) rotateX(10deg);
  animation: deviceFloat 6s ease-in-out infinite;
}

@keyframes deviceFloat {
  0%, 100% { transform: perspective(1000px) rotateY(-20deg) rotateX(10deg) translateY(0); }
  50% { transform: perspective(1000px) rotateY(-15deg) rotateX(5deg) translateY(-20px); }
}

.device-screen {
  position: absolute;
  top: 20px;
  left: 20px;
  right: 20px;
  bottom: 20px;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  border-radius: 20px;
  overflow: hidden;
  padding: 1.5rem;
}

.screen-content {
  position: relative;
  height: 100%;
}

.app-ui {
  height: 100%;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.app-title {
  font-size: 1rem;
  font-weight: 600;
  color: #fff;
  letter-spacing: 0.5px;
}

.app-status {
  padding: 0.3rem 0.8rem;
  background: linear-gradient(135deg, #10b981 0%, #059669 100%);
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 600;
  color: white;
  animation: statusPulse 2s ease-in-out infinite;
}

@keyframes statusPulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.app-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.stat {
  text-align: center;
  padding: 0.8rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.stat-icon {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
}

.stat-value {
  font-size: 1.3rem;
  font-weight: 700;
  color: #fff;
  margin-bottom: 0.2rem;
}

.stat-label {
  font-size: 0.7rem;
  color: rgba(255, 255, 255, 0.6);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.code-preview {
  background: rgba(0, 0, 0, 0.3);
  border-radius: 10px;
  padding: 1rem;
  border: 1px solid rgba(255, 255, 255, 0.1);
  font-family: 'Courier New', monospace;
  font-size: 0.85rem;
  line-height: 1.5;
}

.code-line {
  margin-bottom: 0.5rem;
  animation: codeTyping 4s ease-in-out infinite;
  animation-fill-mode: both;
}

.code-line-1 { animation-delay: 0s; }
.code-line-2 { animation-delay: 0.5s; }
.code-line-3 { animation-delay: 1s; }
.code-line-4 { animation-delay: 1.5s; }

@keyframes codeTyping {
  0% { opacity: 0.3; }
  50% { opacity: 1; }
  100% { opacity: 0.3; }
}

.code-keyword {
  color: #ff79c6;
  font-weight: 600;
}

.code-function {
  color: #50fa7b;
  font-weight: 600;
}

.code-string {
  color: #f1fa8c;
}

.code-comment {
  color: #6272a4;
  font-style: italic;
}

.code-indent::before {
  content: '  ';
}

.live-indicator {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: auto;
  padding: 0.8rem;
  background: rgba(16, 185, 129, 0.1);
  border-radius: 10px;
  border: 1px solid rgba(16, 185, 129, 0.3);
}

.pulse-dot {
  width: 8px;
  height: 8px;
  background: #10b981;
  border-radius: 50%;
  filter: drop-shadow(0 0 8px #10b981);
  animation: pulse 1.5s ease-in-out infinite;
}

.live-text {
  font-size: 0.8rem;
  color: #10b981;
  font-weight: 600;
}

.device-frame {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #2d3748 0%, #4a5568 100%);
  border-radius: 30px;
  box-shadow: 0 50px 100px rgba(0, 0, 0, 0.5),
              0 0 0 1px rgba(255, 255, 255, 0.1) inset;
}

.device-reflections {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  border-radius: 30px;
  overflow: hidden;
}

.reflection {
  position: absolute;
  background: linear-gradient(135deg, 
    rgba(255, 255, 255, 0.1) 0%,
    transparent 50%);
  border-radius: 30px;
}

.reflection-1 {
  top: 10%;
  left: 10%;
  width: 60%;
  height: 40%;
  transform: rotate(45deg);
  opacity: 0.3;
}

.reflection-2 {
  bottom: 20%;
  right: 15%;
  width: 40%;
  height: 30%;
  transform: rotate(-30deg);
  opacity: 0.2;
}

.device-mockup:hover {
  animation: deviceFloatHover 6s ease-in-out infinite;
}

@keyframes deviceFloatHover {
  0%, 100% { 
    transform: perspective(1000px) rotateY(-20deg) rotateX(10deg) translateY(0) scale(1);
  }
  25% { 
    transform: perspective(1000px) rotateY(-15deg) rotateX(5deg) translateY(-10px) scale(1.02);
  }
  50% { 
    transform: perspective(1000px) rotateY(-20deg) rotateX(8deg) translateY(-20px) scale(1.05);
  }
  75% { 
    transform: perspective(1000px) rotateY(-25deg) rotateX(5deg) translateY(-10px) scale(1.02);
  }
}

.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.mouse {
  width: 30px;
  height: 50px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 15px;
  display: flex;
  justify-content: center;
  padding-top: 10px;
}

.wheel {
  width: 4px;
  height: 10px;
  background: var(--text-primary);
  border-radius: 2px;
  animation: scroll 2s infinite;
}

.arrow {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
}

.arrow span {
  display: block;
  width: 8px;
  height: 8px;
  border-right: 2px solid var(--text-primary);
  border-bottom: 2px solid var(--text-primary);
  transform: rotate(45deg);
  animation: arrowDown 2s infinite;
}

.arrow span:nth-child(2) { animation-delay: 0.2s; }
.arrow span:nth-child(3) { animation-delay: 0.4s; }

@keyframes scroll {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(20px); opacity: 0; }
}

@keyframes arrowDown {
  0%, 100% { opacity: 0; }
  50% { opacity: 1; }
}

@media (max-width: 1024px) {
  .container {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 3rem;
  }
  
  .hero-visual {
    order: -1;
  }
  
  .device-mockup {
    width: 300px;
    height: 400px;
  }
  
  .title-layer {
    font-size: 3rem;
  }
  
  .hero-actions {
    justify-content: center;
  }
  
  .tech-stack {
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 100px 1rem 3rem;
  }
  
  .title-layer {
    font-size: 2.5rem;
  }
  
  .hero-subtitle {
    font-size: 1.2rem;
  }
  
  .hero-actions {
    flex-direction: column;
    align-items: center;
  }
  
  .btn {
    width: 100%;
    max-width: 300px;
  }
}
</style>