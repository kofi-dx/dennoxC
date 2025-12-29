<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'

const isScrolled = ref(false)
const isMenuOpen = ref(false)
const isMobile = ref(false)

const checkMobile = () => {
  isMobile.value = window.innerWidth <= 768
}

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
  // Prevent body scroll when menu is open on mobile
  if (isMenuOpen.value && isMobile.value) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
}

const scrollToSection = (id: string) => {
  const element = document.getElementById(id)
  if (element) {
    element.scrollIntoView({ 
      behavior: 'smooth',
      block: 'start'
    })
  }
  isMenuOpen.value = false
  document.body.style.overflow = ''
}

onMounted(() => {
  checkMobile()
  window.addEventListener('scroll', handleScroll)
  window.addEventListener('resize', checkMobile)
  
  // Close menu on escape key
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && isMenuOpen.value) {
      toggleMenu()
    }
  })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('resize', checkMobile)
  document.body.style.overflow = ''
})
</script>

<template>
  <nav class="navbar" :class="{ scrolled: isScrolled, 'menu-open': isMenuOpen }">
    <div class="nav-container">
      <div class="nav-brand">
        <div class="brand-logo-3d" @click="scrollToSection('home')">
          <div class="logo-face front">DT</div>
          <div class="logo-face back"></div>
          <div class="logo-face left"></div>
          <div class="logo-face right"></div>
          <div class="logo-face top"></div>
          <div class="logo-face bottom"></div>
        </div>
        <div class="brand-text">
          <span class="brand-name">Denson</span>
          <span class="brand-tag">Technology</span>
        </div>
      </div>
      
      <div class="nav-links" :class="{ open: isMenuOpen }">
        <a href="#" @click.prevent="scrollToSection('home')" class="nav-link">
          <span class="link-text">Home</span>
          <span class="link-glow"></span>
        </a>
        <a href="#" @click.prevent="scrollToSection('services')" class="nav-link">
          <span class="link-text">Services</span>
          <span class="link-glow"></span>
        </a>
        <a href="#" @click.prevent="scrollToSection('about')" class="nav-link">
          <span class="link-text">About</span>
          <span class="link-glow"></span>
        </a>
        <a href="#" @click.prevent="scrollToSection('contact')" class="nav-link">
          <span class="link-text">Contact</span>
          <span class="link-glow"></span>
        </a>
      </div>
      
      <button class="nav-cta" @click="scrollToSection('contact')" aria-label="Start Project">
        <span>Start Project</span>
        <div class="cta-glow"></div>
      </button>
      
      <button class="menu-toggle" @click="toggleMenu" :aria-expanded="isMenuOpen" aria-label="Toggle menu">
        <div class="hamburger" :class="{ open: isMenuOpen }">
          <span></span>
          <span></span>
          <span></span>
        </div>
      </button>
    </div>
    
    <!-- Mobile overlay -->
    <div v-if="isMenuOpen && isMobile" class="mobile-overlay" @click="toggleMenu"></div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 1.5rem 0;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  background: rgba(10, 10, 15, 0.8);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  -webkit-backdrop-filter: blur(20px); /* Safari support */
}

.navbar.scrolled {
  padding: 1rem 0;
  background: rgba(10, 10, 15, 0.95);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.nav-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 clamp(1rem, 4vw, 2rem);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}

.nav-brand {
  display: flex;
  align-items: center;
  gap: 1rem;
  min-width: 0; /* Prevents flex item overflow */
}

.brand-logo-3d {
  width: clamp(40px, 8vw, 50px);
  height: clamp(40px, 8vw, 50px);
  position: relative;
  transform-style: preserve-3d;
  transform: rotateX(20deg) rotateY(-20deg);
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  flex-shrink: 0;
}

.brand-logo-3d:hover {
  transform: rotateX(10deg) rotateY(10deg) scale(1.1);
}

.logo-face {
  position: absolute;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 800;
  font-size: clamp(1rem, 2vw, 1.2rem);
  background: var(--primary-gradient);
  border: 2px solid rgba(255, 255, 255, 0.2);
}

.logo-face.front { transform: translateZ(20px); }
.logo-face.back { transform: rotateY(180deg) translateZ(20px); }
.logo-face.left { transform: rotateY(-90deg) translateZ(20px); background: var(--secondary-gradient); }
.logo-face.right { transform: rotateY(90deg) translateZ(20px); background: var(--secondary-gradient); }
.logo-face.top { transform: rotateX(90deg) translateZ(20px); background: var(--accent-gradient); }
.logo-face.bottom { transform: rotateX(-90deg) translateZ(20px); background: var(--accent-gradient); }

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0; /* Allows text truncation */
}

.brand-name {
  font-size: clamp(1.25rem, 3vw, 1.5rem);
  font-weight: 800;
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  white-space: nowrap;
}

.brand-tag {
  font-size: clamp(0.7rem, 1.5vw, 0.8rem);
  color: var(--text-secondary);
  letter-spacing: 1px;
  text-transform: uppercase;
  white-space: nowrap;
}

.nav-links {
  display: flex;
  gap: clamp(1.5rem, 3vw, 3rem);
  align-items: center;
}

.nav-link {
  position: relative;
  text-decoration: none;
  color: var(--text-secondary);
  font-weight: 500;
  font-size: clamp(0.85rem, 1.5vw, 0.95rem);
  transition: all 0.3s ease;
  padding: 0.5rem 0;
  overflow: hidden;
  white-space: nowrap;
}

.link-text {
  position: relative;
  z-index: 2;
}

.link-glow {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 2px;
  background: var(--primary-gradient);
  transition: width 0.3s ease;
  border-radius: 2px;
}

.nav-link:hover,
.nav-link:focus {
  color: var(--text-primary);
  outline: none;
}

.nav-link:hover .link-glow,
.nav-link:focus .link-glow {
  width: 100%;
}

.nav-cta {
  position: relative;
  padding: clamp(0.6rem, 2vw, 0.8rem) clamp(1.5rem, 3vw, 2rem);
  background: var(--primary-gradient);
  border: none;
  border-radius: 50px;
  color: white;
  font-weight: 600;
  font-size: clamp(0.8rem, 1.5vw, 0.9rem);
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  z-index: 1;
  white-space: nowrap;
  min-height: 44px;
}

.cta-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s ease;
}

.nav-cta:hover .cta-glow,
.nav-cta:focus .cta-glow {
  left: 100%;
}

.nav-cta:hover,
.nav-cta:focus {
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
  outline: none;
}

.menu-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  min-height: 44px;
  min-width: 44px;
  align-items: center;
  justify-content: center;
}

.hamburger {
  display: flex;
  flex-direction: column;
  gap: 4px;
  width: 24px;
}

.hamburger span {
  display: block;
  width: 100%;
  height: 2px;
  background: white;
  transition: all 0.3s ease;
  border-radius: 2px;
}

.hamburger.open span:nth-child(1) {
  transform: rotate(45deg) translate(6px, 6px);
}

.hamburger.open span:nth-child(2) {
  opacity: 0;
}

.hamburger.open span:nth-child(3) {
  transform: rotate(-45deg) translate(6px, -6px);
}

.mobile-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 999;
}

/* Responsive Media Queries */
@media (max-width: 1024px) {
  .nav-links {
    gap: clamp(1rem, 2vw, 2rem);
  }
}

@media (max-width: 768px) {
  .nav-links {
    position: fixed;
    top: 80px;
    left: 0;
    right: 0;
    background: rgba(10, 10, 15, 0.98);
    backdrop-filter: blur(30px);
    -webkit-backdrop-filter: blur(30px);
    flex-direction: column;
    padding: 2rem clamp(1rem, 4vw, 2rem);
    gap: 1.5rem;
    transform: translateY(-100%);
    opacity: 0;
    visibility: hidden;
    transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    z-index: 1001;
    max-height: calc(100vh - 80px);
    overflow-y: auto;
  }
  
  .nav-links.open {
    transform: translateY(0);
    opacity: 1;
    visibility: visible;
  }
  
  .nav-link {
    font-size: 1.1rem;
    padding: 0.75rem 0;
    width: 100%;
    text-align: center;
  }
  
  .nav-cta {
    display: none;
  }
  
  .mobile-cta {
    display: block;
    width: 100%;
    margin-top: 1rem;
    padding: 1rem;
    font-size: 1rem;
  }
  
  .menu-toggle {
    display: flex;
  }
  
  .navbar.menu-open {
    background: rgba(10, 10, 15, 0.98);
  }
}

@media (max-width: 480px) {
  .nav-container {
    padding: 0 1rem;
  }
  
  .brand-logo-3d {
    width: 36px;
    height: 36px;
  }
  
  .logo-face.front {
    font-size: 0.9rem;
  }
  
  .brand-name {
    font-size: 1.1rem;
  }
  
  .brand-tag {
    font-size: 0.65rem;
    letter-spacing: 0.5px;
  }
  
  .navbar.scrolled {
    padding: 0.75rem 0;
  }
}

/* iPhone X and newer safe area support */
@supports (padding: max(0px)) {
  .nav-container {
    padding-left: max(clamp(1rem, 4vw, 2rem), env(safe-area-inset-left));
    padding-right: max(clamp(1rem, 4vw, 2rem), env(safe-area-inset-right));
  }
}

/* Reduced motion preference */
@media (prefers-reduced-motion: reduce) {
  .navbar,
  .nav-link,
  .nav-cta,
  .brand-logo-3d {
    transition: none;
  }
  
  .hamburger span {
    transition: none;
  }
}

/* High contrast mode */
@media (prefers-contrast: high) {
  .navbar {
    background: rgba(10, 10, 15, 0.95);
    border-bottom: 2px solid white;
  }
  
  .nav-link {
    color: var(--text-primary);
  }
}
</style>