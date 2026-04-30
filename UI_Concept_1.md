# PFD Royalty & Campaigns – Landing Page Concept #1

## Design Philosophy
Modern sports fan engagement platform blending **Fenerbahçe's passionate navy-and-yellow identity** with **cutting-edge gamification aesthetics**. The design emphasizes energy, community, and competitive spirit through bold typography, dynamic gradients, and micro-interactions.

---

## Color Palette

```css
/* Primary Brand Colors */
--navy-primary: #001F3F;
--yellow-primary: #FFD700;
--yellow-accent: #FFC107;

/* Glassmorphism & Gradients */
--glass-bg: rgba(0, 31, 63, 0.7);
--glass-border: rgba(255, 215, 0, 0.2);
--gradient-hero: linear-gradient(135deg, #001F3F 0%, #003D7A 50%, #FFD700 100%);
--gradient-card: linear-gradient(145deg, rgba(255,215,0,0.1) 0%, rgba(0,31,63,0.9) 100%);

/* Functional Colors */
--success-green: #00E676;
--alert-red: #FF1744;
--neutral-gray: #E0E0E0;
--text-light: #FFFFFF;
--text-muted: rgba(255,255,255,0.7);
```

---

## Typography System

```css
/* Headings - Bold, Sporty */
font-family: 'Montserrat', 'Poppins', sans-serif;
--h1: 700 64px/1.2;
--h2: 700 48px/1.3;
--h3: 600 32px/1.4;

/* Body - Clean, Readable */
font-family: 'Inter', 'Roboto', sans-serif;
--body-lg: 400 18px/1.6;
--body-md: 400 16px/1.5;
--body-sm: 400 14px/1.5;

/* Accents */
--label-caps: 700 12px/1.4 uppercase;
letter-spacing: 1.5px;
```

---

## Layout Structure

### 1. Hero Section (Full Viewport)

```html
<section class="hero-section">
  <div class="hero-gradient-overlay"></div>
  
  <nav class="navbar-glass">
    <div class="logo-container">
      <img src="/assets/pfd-logo.svg" alt="PFD Prague 2013" />
      <span class="logo-text">FENERBAHÇE PRAGUE</span>
    </div>
    <ul class="nav-links">
      <li><a href="#campaigns">Campaigns</a></li>
      <li><a href="#leaderboard">Leaderboard</a></li>
      <li><a href="#elections">Elections</a></li>
      <li class="cta-nav"><a href="#login">Fan Login</a></li>
    </ul>
  </nav>

  <div class="hero-content">
    <h1 class="hero-title glitch-effect">
      UNITE. COMPETE. <br/>
      <span class="highlight-yellow">CONQUER.</span>
    </h1>
    <p class="hero-subtitle">
      The ultimate fan loyalty platform. Earn royalty points, dominate campaigns, 
      and shape the future of Fenerbahçe Prague.
    </p>
    <div class="cta-buttons">
      <button class="btn-primary pulse-animation">
        🔥 Start Earning Points
      </button>
      <button class="btn-secondary">
        📊 View Leaderboard
      </button>
    </div>
  </div>

  <div class="hero-stats-bar">
    <div class="stat-card">
      <span class="stat-number">10,247</span>
      <span class="stat-label">Active Fans</span>
    </div>
    <div class="stat-card">
      <span class="stat-number">127</span>
      <span class="stat-label">Live Campaigns</span>
    </div>
    <div class="stat-card">
      <span class="stat-number">3.2M</span>
      <span class="stat-label">Points Awarded</span>
    </div>
  </div>
</section>
```

**Visual Treatment:**
- **Background:** Animated navy-to-yellow gradient mesh with subtle stadium silhouette overlay
- **Navbar:** Glassmorphic blur (`backdrop-filter: blur(20px)`) with yellow border glow
- **Title:** Glitch effect on hover, yellow stroke outline
- **CTA Buttons:** Primary = yellow with navy hover lift, Secondary = outlined with ripple effect

---

### 2. Features Showcase (Grid Layout)

```html
<section class="features-grid">
  <h2 class="section-title">HOW IT WORKS</h2>
  
  <div class="feature-cards">
    <!-- Card 1: Membership -->
    <div class="feature-card card-hover-lift">
      <div class="icon-container">
        <img src="/icons/membership.svg" class="icon-glow" />
      </div>
      <h3>Digital Membership</h3>
      <p>Scan your QR at fan houses. Every entry, every purchase, every moment counts.</p>
      <a href="#" class="link-arrow">Learn More →</a>
    </div>

    <!-- Card 2: Campaigns -->
    <div class="feature-card card-hover-lift">
      <div class="icon-container">
        <img src="/icons/trophy.svg" class="icon-glow" />
      </div>
      <h3>Epic Campaigns</h3>
      <p>Match predictions, spending challenges, election voting — compete for glory.</p>
      <a href="#" class="link-arrow">Join Now →</a>
    </div>

    <!-- Card 3: Leaderboard -->
    <div class="feature-card card-hover-lift">
      <div class="icon-container">
        <img src="/icons/podium.svg" class="icon-glow" />
      </div>
      <h3>Global Rankings</h3>
      <p>Climb the leaderboard. Prove you're the ultimate fan. Share your victories.</p>
      <a href="#" class="link-arrow">Check Rank →</a>
    </div>

    <!-- Card 4: Elections -->
    <div class="feature-card card-hover-lift">
      <div class="icon-container">
        <img src="/icons/vote.svg" class="icon-glow" />
      </div>
      <h3>Club Elections</h3>
      <p>Vote for leadership. Nominate candidates. Democracy meets fan passion.</p>
      <a href="#" class="link-arrow">Vote Now →</a>
    </div>
  </div>
</section>
```

**Visual Treatment:**
- **Grid:** 4-column responsive (2 cols tablet, 1 col mobile)
- **Cards:** Glassmorphic dark backgrounds with yellow border on hover
- **Icons:** Neon yellow glow filter (`drop-shadow: 0 0 20px #FFD700`)
- **Hover:** Card lifts 8px with smooth transition

---

### 3. Live Leaderboard Preview

```html
<section class="leaderboard-preview">
  <h2 class="section-title">TOP FANS THIS WEEK</h2>
  
  <div class="leaderboard-container glass-panel">
    <div class="leaderboard-header">
      <span>Rank</span>
      <span>Fan Name</span>
      <span>Points</span>
      <span>Streak</span>
    </div>

    <div class="leaderboard-row rank-1">
      <span class="rank-badge gold">🥇 1</span>
      <div class="fan-info">
        <img src="/avatars/fan1.jpg" class="avatar-ring" />
        <span class="fan-name">Emre K.</span>
      </div>
      <span class="points-display">12,480</span>
      <span class="streak-badge">🔥 14 days</span>
    </div>

    <div class="leaderboard-row rank-2">
      <span class="rank-badge silver">🥈 2</span>
      <div class="fan-info">
        <img src="/avatars/fan2.jpg" class="avatar-ring" />
        <span class="fan-name">Ahmet S.</span>
      </div>
      <span class="points-display">11,220</span>
      <span class="streak-badge">🔥 9 days</span>
    </div>

    <div class="leaderboard-row rank-3">
      <span class="rank-badge bronze">🥉 3</span>
      <div class="fan-info">
        <img src="/avatars/fan3.jpg" class="avatar-ring" />
        <span class="fan-name">Zeynep D.</span>
      </div>
      <span class="points-display">9,850</span>
      <span class="streak-badge">🔥 6 days</span>
    </div>
  </div>

  <button class="btn-secondary full-width">View Full Leaderboard</button>
</section>
```

**Visual Treatment:**
- **Panel:** Dark glass background with subtle grid lines
- **Rank Badges:** Gradient gold/silver/bronze circles with emoji icons
- **Avatars:** Yellow ring border with pulse animation
- **Points:** Large bold numbers with counter animation on scroll into view

---

### 4. Campaign Carousel

```html
<section class="campaigns-carousel">
  <h2 class="section-title">ACTIVE CAMPAIGNS</h2>
  
  <div class="carousel-wrapper">
    <div class="campaign-card card-tilt">
      <div class="campaign-badge">LIVE NOW</div>
      <img src="/campaigns/derby-prediction.jpg" class="campaign-image" />
      <div class="campaign-content">
        <h3>Derby Match Prediction</h3>
        <p>Predict the score, win exclusive rewards</p>
        <div class="campaign-meta">
          <span>⏱ 2 days left</span>
          <span>👥 1,247 participants</span>
        </div>
        <button class="btn-primary">Join Campaign</button>
      </div>
    </div>

    <div class="campaign-card card-tilt">
      <div class="campaign-badge election">ELECTION</div>
      <img src="/campaigns/president-vote.jpg" class="campaign-image" />
      <div class="campaign-content">
        <h3>Club President Vote 2026</h3>
        <p>Cast your ballot for the next leader</p>
        <div class="campaign-meta">
          <span>⏱ 5 days left</span>
          <span>🗳 3 candidates</span>
        </div>
        <button class="btn-primary">Vote Now</button>
      </div>
    </div>

    <div class="campaign-card card-tilt">
      <div class="campaign-badge">SEASONAL</div>
      <img src="/campaigns/spending-challenge.jpg" class="campaign-image" />
      <div class="campaign-content">
        <h3>€500 Spending Challenge</h3>
        <p>Reach the milestone, unlock VIP access</p>
        <div class="campaign-meta">
          <span>⏱ 14 days left</span>
          <span>💰 €127 avg spent</span>
        </div>
        <button class="btn-primary">Track Progress</button>
      </div>
    </div>
  </div>

  <div class="carousel-nav">
    <button class="nav-dot active"></button>
    <button class="nav-dot"></button>
    <button class="nav-dot"></button>
  </div>
</section>
```

**Visual Treatment:**
- **Cards:** 3D tilt effect on mouse move (using `transform: perspective`)
- **Badges:** Floating yellow pill badges with animation
- **Images:** Overlay gradient from transparent to navy
- **Carousel:** Horizontal scroll snap with smooth transitions

---

### 5. Social Proof Section

```html
<section class="social-proof">
  <h2 class="section-title">SHARE YOUR GLORY</h2>
  
  <div class="share-grid">
    <div class="share-card">
      <img src="/shares/rank-share.jpg" alt="Rank 1 Share" />
      <div class="share-overlay">
        <span class="share-label">🏆 Rank #1 Screenshot</span>
        <div class="share-buttons">
          <button class="share-btn twitter">Twitter</button>
          <button class="share-btn instagram">Instagram</button>
        </div>
      </div>
    </div>

    <div class="share-card">
      <img src="/shares/poll-win.jpg" alt="Poll Win" />
      <div class="share-overlay">
        <span class="share-label">✅ Correct Prediction</span>
        <div class="share-buttons">
          <button class="share-btn facebook">Facebook</button>
          <button class="share-btn whatsapp">WhatsApp</button>
        </div>
      </div>
    </div>

    <div class="share-card">
      <img src="/shares/streak-badge.jpg" alt="Streak Badge" />
      <div class="share-overlay">
        <span class="share-label">🔥 30-Day Streak</span>
        <div class="share-buttons">
          <button class="share-btn twitter">Twitter</button>
          <button class="share-btn instagram">Instagram</button>
        </div>
      </div>
    </div>
  </div>
</section>
```

**Visual Treatment:**
- **Cards:** Hover reveals share overlay with blur backdrop
- **Share Buttons:** Brand-colored icons with ripple effect
- **Grid:** Masonry layout with staggered animations

---

### 6. Footer (Glass Panel)

```html
<footer class="footer-glass">
  <div class="footer-grid">
    <div class="footer-col">
      <h4>Platform</h4>
      <ul>
        <li><a href="#campaigns">Campaigns</a></li>
        <li><a href="#leaderboard">Leaderboard</a></li>
        <li><a href="#elections">Elections</a></li>
        <li><a href="#rewards">Rewards</a></li>
      </ul>
    </div>

    <div class="footer-col">
      <h4>Community</h4>
      <ul>
        <li><a href="#events">Fan Events</a></li>
        <li><a href="#houses">Fan Houses</a></li>
        <li><a href="#rules">Rules & FAQs</a></li>
      </ul>
    </div>

    <div class="footer-col">
      <h4>Connect</h4>
      <div class="social-icons">
        <a href="#" class="social-icon twitter">🐦</a>
        <a href="#" class="social-icon instagram">📷</a>
        <a href="#" class="social-icon facebook">📘</a>
      </div>
    </div>

    <div class="footer-col">
      <h4>Admin</h4>
      <a href="/admin" class="admin-link">🔐 Admin Portal</a>
    </div>
  </div>

  <div class="footer-bottom">
    <p>© 2026 Fenerbahçeliler Derneği