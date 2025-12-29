<script setup lang="ts">
import { RouterView } from 'vue-router'
import { onMounted } from 'vue'

onMounted(() => {
  // Add mouse move parallax effect
  document.addEventListener('mousemove', (e) => {
    const x = (window.innerWidth - e.pageX * 2) / 90
    const y = (window.innerHeight - e.pageY * 2) / 90
    
    document.querySelectorAll('.parallax-layer').forEach((layer, index) => {
      const speed = (index + 1) * 0.5
      // Type-safe approach
      const htmlLayer = layer as HTMLElement
      htmlLayer.style.transform = `translate(${x * speed}px, ${y * speed}px)`
    })
  })
  
  // Handle window resize for responsiveness
  const handleResize = () => {
    // Adjust parallax effect sensitivity based on screen size
    const isMobile = window.innerWidth <= 768
    document.body.classList.toggle('mobile-device', isMobile)
  }
  
  window.addEventListener('resize', handleResize)
  handleResize() // Initial check
})
</script>

<template>
  <RouterView />
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --secondary-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  --accent-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  --dark-bg: #0a0a0f;
  --card-bg: rgba(255, 255, 255, 0.05);
  --text-primary: #ffffff;
  --text-secondary: rgba(255, 255, 255, 0.7);
  --glow-color: rgba(102, 126, 234, 0.5);
  
  /* Responsive variables */
  --container-padding: clamp(1rem, 5vw, 2rem);
  --section-padding: clamp(2rem, 8vw, 4rem);
  --font-size-small: clamp(0.875rem, 2vw, 1rem);
  --font-size-base: clamp(1rem, 2.5vw, 1.125rem);
  --font-size-large: clamp(1.5rem, 4vw, 2rem);
  --font-size-xlarge: clamp(2rem, 6vw, 3rem);
}

html {
  font-size: 16px;
  overflow-x: hidden;
  -webkit-text-size-adjust: 100%;
  -ms-text-size-adjust: 100%;
}

body {
  font-family: 'Inter', sans-serif;
  background: var(--dark-bg);
  color: var(--text-primary);
  line-height: 1.6;
  overflow-x: hidden;
  min-height: 100vh;
  width: 100%;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Responsive container */
.container {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 var(--container-padding);
}

/* Mobile-specific adjustments */
.mobile-device .background-layer,
.mobile-device .parallax-layer {
  animation: none !important;
  transform: none !important;
}

/* Touch-friendly buttons */
button, 
a {
  min-height: 44px;
  min-width: 44px;
}

/* 3D Background effects - Responsive */
.background-layer {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  pointer-events: none;
}

.grid-pattern {
  position: absolute;
  width: 200%;
  height: 200%;
  background: 
    linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px);
  background-size: clamp(30px, 5vw, 50px) clamp(30px, 5vw, 50px);
  animation: gridMove 20s linear infinite;
}

@keyframes gridMove {
  0% { transform: translate(0, 0); }
  100% { transform: translate(-50px, -50px); }
}

.glow-orbs {
  position: absolute;
  width: 100%;
  height: 100%;
  filter: blur(40px);
  opacity: 0.15;
}

.glow-orbs::before,
.glow-orbs::after {
  content: '';
  position: absolute;
  border-radius: 50%;
  background: var(--glow-color);
}

.glow-orbs::before {
  width: clamp(200px, 40vw, 300px);
  height: clamp(200px, 40vw, 300px);
  top: 20%;
  left: 10%;
  animation: float 20s ease-in-out infinite;
}

.glow-orbs::after {
  width: clamp(150px, 30vw, 200px);
  height: clamp(150px, 30vw, 200px);
  bottom: 20%;
  right: 10%;
  background: var(--secondary-gradient);
  animation: float 15s ease-in-out infinite reverse;
}

@keyframes float {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-20px) scale(1.1); }
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.05);
}

::-webkit-scrollbar-thumb {
  background: var(--primary-gradient);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--secondary-gradient);
}

/* Responsive Media Queries */
@media (max-width: 1200px) {
  :root {
    --font-size-xlarge: clamp(1.75rem, 5vw, 2.5rem);
  }
}

@media (max-width: 768px) {
  html {
    font-size: 14px;
  }
  
  .grid-pattern {
    animation-duration: 40s;
  }
  
  .glow-orbs::before,
  .glow-orbs::after {
    opacity: 0.1;
  }
  
  /* Disable parallax on mobile for performance */
  .parallax-layer {
    transform: none !important;
  }
}

@media (max-width: 480px) {
  html {
    font-size: 13px;
  }
  
  .grid-pattern {
    background-size: 30px 30px;
  }
}

/* iPhone notch/punch-hole safe areas */
@supports (padding: max(0px)) {
  body {
    padding-left: min(0px, env(safe-area-inset-left));
    padding-right: min(0px, env(safe-area-inset-right));
    padding-top: min(0px, env(safe-area-inset-top));
  }
}

/* Prevent text size adjustment on orientation change */
html {
  -webkit-text-size-adjust: 100%;
}

/* Smooth scrolling for all devices */
@media (prefers-reduced-motion: no-preference) {
  html {
    scroll-behavior: smooth;
  }
}

/* High contrast mode support */
@media (prefers-contrast: high) {
  :root {
    --text-primary: #ffffff;
    --text-secondary: #cccccc;
  }
}

/* Reduced motion preference */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
</style>