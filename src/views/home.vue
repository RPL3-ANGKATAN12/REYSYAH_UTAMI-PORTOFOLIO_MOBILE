<template>
  <div class="container">
    <!-- Navbar dengan efek blur -->
    <nav class="navbar">
      <div class="logo">
        <h1>rey<span>.</span></h1>
      </div>

      <ul class="nav-links">
        <li><a href="#home" class="nav-link active">beranda</a></li>
        <li><a href="#about" class="nav-link">tentang</a></li>
        <li><a href="#projects" class="nav-link">proyek</a></li>
        <li><a href="#contact" class="nav-link">kontak</a></li>
      </ul>

      <div class="menu-toggle">
        <span></span>
        <span></span>
        <span></span>
      </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
      <div class="hero-content">
        <div class="badge">👋 Welcome to my portfolio</div>
        <h1 class="glow-text">halo, saya <span class="highlight">rey</span></h1>
        <div class="typing-wrapper">
          <p class="typing-text">Frontend Developer & UI Designer</p>
        </div>
        <p class="description">
          Saya adalah seorang pengembang frontend dan desainer UI yang berdedikasi 
          untuk menciptakan pengalaman digital yang indah, cepat, dan responsif.
        </p>
        <div class="cta-buttons">
          <button class="btn-primary" @click="scrollToProjects">
            lihat proyek
            <span class="arrow">→</span>
          </button>
          <button class="btn-secondary" @click="scrollToContact">
            hubungi saya
          </button>
        </div>

        <div class="social-links">
          <a href="#" class="social-icon">🐙</a>
          <a href="#" class="social-icon">💼</a>
          <a href="#" class="social-icon">📧</a>
          <a href="#" class="social-icon">📱</a>
        </div>
      </div>

      <div class="hero-image">
        <div class="image-wrapper">
          <div class="image-border"></div>
          <img
            src="../assets/rey.jpg"
            alt="Profile Rey"
          >
          <div class="status-card">
            <span class="status-dot"></span>
            Available for work
          </div>
        </div>
      </div>
    </section>


  

    

    <!-- Footer -->
    <footer class="footer">
      <p>© 2024 Rey. Dibuat dengan ❤️ untuk pengalaman web yang lebih baik.</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      projects: [
        {
          title: 'E-Commerce App',
          desc: 'Aplikasi belanja online modern dengan fitur keranjang dan pembayaran',
          tech: ['Vue.js', 'Vuex', 'Tailwind']
        },
        {
          title: 'Portfolio Dashboard',
          desc: 'Dashboard analytics untuk monitoring performa website',
          tech: ['React', 'Chart.js', 'Firebase']
        },
        {
          title: 'Task Manager',
          desc: 'Aplikasi manajemen tugas dengan drag-drop dan real-time update',
          tech: ['Vue.js', 'Django', 'PostgreSQL']
        }
      ]
    }
  },
  methods: {
    scrollToProjects() {
      document.getElementById('projects').scrollIntoView({ behavior: 'smooth' })
    },
    scrollToContact() {
      document.getElementById('contact').scrollIntoView({ behavior: 'smooth' })
    },
    submitForm() {
      alert('Terima kasih! Pesan Anda akan segera direspon.')
    }
  },
  mounted() {
    // Add scroll animation
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
        }
      })
    }, { threshold: 0.1 })

    document.querySelectorAll('section').forEach(section => {
      observer.observe(section)
    })

    // Mobile menu toggle
    const menuToggle = document.querySelector('.menu-toggle')
    const navLinks = document.querySelector('.nav-links')
    
    if (menuToggle) {
      menuToggle.addEventListener('click', () => {
        navLinks.classList.toggle('active')
        menuToggle.classList.toggle('active')
      })
    }
  }
}
</script>

