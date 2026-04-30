# PragFenerbahce Landing Page & UI Concept #2

## Design Philosophy
**"The Pulse of Prague, The Heart of Fenerbahçe"**

A dynamic, immersive digital experience that merges Prague's architectural elegance with Fenerbahçe's passionate sporting spirit. This concept emphasizes community participation, real-time engagement, and a bold visual identity that celebrates both cities.

---

## Color Palette

```css
:root {
  /* Primary Brand Colors */
  --fb-navy: #000D33;
  --fb-yellow: #FFD700;
  --fb-canary: #FEE101;
  
  /* Prague Accent Colors */
  --prague-gold: #C8A050;
  --prague-stone: #8B8680;
  
  /* UI System Colors */
  --surface-dark: #0A1128;
  --surface-mid: #1A2440;
  --surface-light: #2A3550;
  --text-primary: #FFFFFF;
  --text-secondary: #B8C4D8;
  --accent-glow: #FFE55C;
  
  /* Semantic Colors */
  --success: #4ADE80;
  --warning: #FCD34D;
  --error: #EF4444;
  --info: #60A5FA;
}
```

---

## Typography System

```css
/* Headings */
--font-primary: 'Montserrat', sans-serif; /* Bold, Modern */
--font-secondary: 'Inter', sans-serif; /* Clean, Readable */
--font-accent: 'Bebas Neue', cursive; /* Stadium Display Style */

/* Font Scales */
--text-hero: clamp(3rem, 8vw, 7rem);
--text-h1: clamp(2.5rem, 6vw, 4.5rem);
--text-h2: clamp(2rem, 5vw, 3.5rem);
--text-h3: clamp(1.5rem, 4vw, 2.5rem);
--text-body-lg: 1.25rem;
--text-body: 1rem;
--text-sm: 0.875rem;
```

---

## Hero Section: "Stadium Gate Experience"

### Layout Structure
```
┌─────────────────────────────────────────────────────────────┐
│  [LOGO]                    PRAG                   [LANG: CZ/EN/TR] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│           ╔══════════════════════════════════╗             │
│           ║                                  ║             │
│           ║   FENERBAHÇELILER DERNEĞI       ║             │
│           ║         PRAG 2013               ║             │
│           ║                                  ║             │
│           ║  [ANIMATED CROWD SILHOUETTES]   ║             │
│           ║                                  ║             │
│           ╚══════════════════════════════════╝             │
│                                                             │
│              Join 500+ Fans in Prague                      │
│                                                             │
│     [🎫 Become a Member] [📊 Live Leaderboard]            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Visual Elements

**Background Animation:**
- Animated geometric patterns inspired by Fenerbahçe's stadium lighting
- Subtle parallax scrolling creating depth
- Gradient overlay from navy (#000D33) to transparent
- Video loop option: fans celebrating in Prague's streets (muted, autoplay)

**Hero Content Card:**
```html
<div class="hero-card">
  <div class="shield-emblem">
    <!-- Animated SVG shield with glowing edges -->
    <svg class="shield-glow"></svg>
  </div>
  
  <h1 class="hero-title">
    <span class="gradient-text">FENERBAHÇE</span>
    <span class="highlight-yellow">IN PRAGUE</span>
  </h1>
  
  <p class="hero-subtitle">
    The Official Fan Club Since 2013
  </p>
  
  <div class="hero-stats">
    <div class="stat-item">
      <span class="stat-number">500+</span>
      <span class="stat-label">Active Members</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">50+</span>
      <span class="stat-label">Events Annually</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">13</span>
      <span class="stat-label">Years Strong</span>
    </div>
  </div>
  
  <div class="cta-group">
    <button class="btn-primary">
      <span>Join the Club</span>
      <span class="btn-glow"></span>
    </button>
    <button class="btn-secondary">
      <span>Next Match</span>
    </button>
  </div>
</div>
```

**CSS Effects:**
```css
.hero-card {
  background: linear-gradient(135deg, 
    rgba(0, 13, 51, 0.95) 0%, 
    rgba(26, 36, 64, 0.85) 100%);
  backdrop-filter: blur(20px);
  border: 2px solid rgba(255, 215, 0, 0.3);
  box-shadow: 
    0 20px 60px rgba(0, 13, 51, 0.6),
    0 0 0 1px rgba(255, 215, 0, 0.1) inset,
    0 0 40px rgba(255, 215, 0, 0.2);
  border-radius: 24px;
  padding: 3rem;
  position: relative;
  overflow: hidden;
}

.hero-card::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(
    circle,
    rgba(255, 215, 0, 0.1) 0%,
    transparent 70%
  );
  animation: pulse 3s ease-in-out infinite;
}

.gradient-text {
  background: linear-gradient(135deg, #FFD700 0%, #FEE101 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 900;
  letter-spacing: 0.05em;
}
```

---

## Section 2: Interactive Match Prediction Wall

### Layout
```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│              🔮 PREDICT THE NEXT MATCH                      │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                                                       │  │
│  │   FENERBAHÇE  [3] - [1]  GALATASARAY                │  │
│  │                                                       │  │
│  │   🏟️ Şükrü Saracoğlu Stadium                        │  │
│  │   📅 March 15, 2026 | 20:00 CET                     │  │
│  │                                                       │  │
│  │   ┌───────────────────────────────────────────────┐ │  │
│  │   │  YOUR PREDICTION                               │ │  │
│  │   │  [  ] - [  ]                                   │ │  │
│  │   │                                                │ │  │
│  │   │  [Submit & Earn 50 Points] 👑                │ │  │
│  │   └───────────────────────────────────────────────┘ │  │
│  │                                                       │  │
│  │   Community Predictions:                             │  │
│  │   ████████████░░░░░░ 65% Fenerbahçe Win             │  │
│  │   ██████░░░░░░░░░░░░ 25% Draw                       │  │
│  │   ███░░░░░░░░░░░░░░░ 10% Away Win                   │  │
│  │                                                       │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Component Features

**Match Card Design:**
```css
.match-card {
  background: linear-gradient(
    to bottom right,
    var(--surface-dark) 0%,
    var(--surface-mid) 100%
  );
  border-left: 4px solid var(--fb-yellow);
  padding: 2rem;
  border-radius: 16px;
  position: relative;
  overflow: hidden;
}

.match-card::after {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 200px;
  height: 200px;
  background: radial-gradient(
    circle,
    rgba(255, 215, 0, 0.1) 0%,
    transparent 70%
  );
  pointer-events: none;
}

.team-logo {
  width: 80px;
  height: 80px;
  object-fit: contain;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.4));
  transition: transform 0.3s ease;
}

.team-logo:hover {
  transform: scale(1.1) rotate(-5deg);
}

.score-input {
  background: var(--surface-light);
  border: 2px solid rgba(255, 215, 0, 0.2);
  color: var(--text-primary);
  font-size: 2rem;
  font-weight: bold;
  text-align: center;
  width: 80px;
  padding: 0.5rem;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.score-input:focus {
  border-color: var(--fb-yellow);
  box-shadow: 0 0 0 4px rgba(255, 215, 0, 0.2);
  outline: none;
}
```

**Prediction Stats Bar:**
```html
<div class="prediction-stats">
  <div class="stat-bar">
    <div class="bar-fill bar-win" style="width: 65%">
      <span class="bar-label">65% Win</span>
    </div>
  </div>
  <div class="stat-bar">
    <div class="bar-fill bar-draw" style="width: 25%">
      <span class="bar-label">25% Draw</span>
    </div>
  </div>
  <div class="stat-bar">
    <div class="bar-fill bar-loss" style="width: 10%">
      <span class="bar-label">10% Loss</span>
    </div>
  </div>
</div>
```

---

## Section 3: Royalty Leaderboard Showcase

### Layout
```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│              👑 ROYALTY LEADERBOARD                         │
│              Top Fans This Season                           │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  #  │  Name          │  Points  │  Streak  │  Badge │  │
│  ├─────┼────────────────┼──────────┼──────────┼────────┤  │
│  │ 🥇  │  Ahmet K.      │  2,450   │  12 🔥   │  💎    │  │
│  │ 🥈  │  Zeynep M.     │  2,180   │  8 🔥    │  ⭐    │  │
│  │ 🥉  │  Mehmet Y.     │  1,920   │  15 🔥   │  👑    │  │
│  │  4  │  Ayşe T.       │  1,750   │  5 🔥    │  🏅    │  │
│  │  5  │  Can B.        │  1,640   │  9 🔥    │  ⚡    │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                             │
│         [View Full Leaderboard →]                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Leaderboard Card Design

**HTML Structure:**
```html
<div class="leaderboard-container">
  <div class="leaderboard-header">
    <h2 class="section-title">
      <span class="title-icon">👑</span>
      <span>Royalty Leaderboard</span>
    </h2>
    <p class="section-subtitle">
      Compete, Earn, Celebrate
    </p>
  </div>
  
  <div class="leaderboard-table">
    <div class="leaderboard-row rank-1">
      <div class="rank-badge gold">
        <span class="rank-icon">🥇</span>
        <span class="rank-number">1</span>
      </div>
      
      <div class="user-info">
        <img src="avatar.jpg" alt="User" class="user-avatar" />
        <div class="user-details">
          <span class="user-name">Ahmet K.</span>
          <span class="user-location">📍 Prague 1</span>
        </div>
      </div>
      
      <div class="points-display">
        <span class="points-value">2,450</span>
        <span class="points-label">points</span>
      </div>
      
      <div class="streak-display">
        <span class="streak-icon">🔥</span>
        <span class="streak-value">12</span>
      </div>
      
      <div class="badge-display">
        <span class="achievement-badge diamond">💎</span>
      </div>
    </div>
    
    <!-- Repeat for other ranks with different styles -->
  </div>
  
  <button class="btn-view-all">
    <span>View Full Leaderboard</span>
    <span class="btn-arrow">→</span>
  </button>
</div>
```

**CSS Styling:**
```css
.leaderboard-container {
  background: linear-gradient(
    135deg,
    var(--surface-dark) 0%,
    var(--surface-mid) 100%
  );
  border-radius: 20px;
  padding: 3rem 2rem;
  position: relative;
  overflow: hidden;
}

.leaderboard-container::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: rad