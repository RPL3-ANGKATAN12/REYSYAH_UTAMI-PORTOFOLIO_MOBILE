<!-- Projects Section -->
    <section id="projects" class="projects">
      <div class="section-header">
        <h2>proyek <span class="highlight">unggulan</span></h2>
        <div class="underline"></div>
      </div>

      <div class="project-grid">
        <div v-for="(project, index) in projects" :key="index" class="project-card">
          <div class="project-image">
            <div class="project-placeholder">🖼️</div>
          </div>
          <div class="project-info">
            <h3>{{ project.title }}</h3>
            <p>{{ project.desc }}</p>
            <div class="project-tech">
              <span v-for="tech in project.tech" :key="tech">{{ tech }}</span>
            </div>
            <div class="project-links">
              <a href="#" class="project-link">Live Demo →</a>
              <a href="#" class="project-link">Source Code</a>
            </div>
          </div>
        </div>
      </div>
    </section>