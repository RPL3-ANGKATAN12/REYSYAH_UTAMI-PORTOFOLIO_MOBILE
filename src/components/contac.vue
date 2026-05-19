<!-- Contact Section -->
    <section id="contact" class="contact">
      <div class="section-header">
        <h2>hubungi <span class="highlight">saya</span></h2>
        <div class="underline"></div>
      </div>

      <div class="contact-content">
        <div class="contact-info">
          <h3>Mari Bekerja Sama!</h3>
          <p>Ada proyek menarik? Jangan ragu untuk menghubungi saya. Saya selalu terbuka untuk diskusi dan kolaborasi baru.</p>
          
          <div class="contact-details">
            <div class="contact-item">📧 rey@example.com</div>
            <div class="contact-item">📱 +62 812 3456 7890</div>
            <div class="contact-item">📍 Jakarta, Indonesia</div>
          </div>
        </div>

        <form class="contact-form" @submit.prevent="submitForm">
          <input type="text" placeholder="Nama lengkap" required>
          <input type="email" placeholder="Email" required>
          <textarea placeholder="Pesan" rows="5" required></textarea>
          <button type="submit" class="btn-primary">Kirim Pesan</button>
        </form>
      </div>
    </section>