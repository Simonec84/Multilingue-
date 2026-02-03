* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
  background: radial-gradient(circle at top, #f8fafc 0%, #e2f1ff 40%, #f1f5f9 100%);
  color: #0f172a;
}

h1,
h2,
p {
  margin: 0;
}

a {
  color: inherit;
  text-decoration: none;
}

.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 6vw;
  background: rgba(255, 255, 255, 0.75);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(148, 163, 184, 0.3);
  gap: 24px;
  flex-wrap: wrap;
}

.brand {
  display: flex;
  align-items: center;
  gap: 18px;
}

.logo {
  width: 64px;
  height: 64px;
  border-radius: 18px;
  box-shadow: 0 16px 30px rgba(15, 23, 42, 0.18);
  background: white;
  display: grid;
  place-items: center;
  padding: 8px;
}

.logo svg {
  width: 100%;
  height: 100%;
}

.brand-title {
  font-size: 1.4rem;
  font-weight: 700;
}

.brand-subtitle {
  color: #475569;
  font-size: 0.95rem;
}

.language-picker {
  display: flex;
  align-items: center;
  gap: 12px;
  color: #334155;
  font-weight: 600;
}

.language-picker select {
  border-radius: 999px;
  border: 1px solid #cbd5f5;
  padding: 8px 14px;
  font-size: 0.95rem;
  background: white;
  box-shadow: 0 8px 18px rgba(15, 23, 42, 0.1);
}

.page {
  padding: 40px 6vw 60px;
  display: flex;
  flex-direction: column;
  gap: 36px;
}

.hero {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 32px;
  align-items: center;
}

.hero-text h1 {
  font-size: clamp(2rem, 3vw, 3rem);
  font-weight: 800;
  margin-bottom: 18px;
}

.hero-description {
  font-size: 1.05rem;
  line-height: 1.7;
  color: #334155;
  margin-bottom: 24px;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 20px;
}

.primary-btn,
.ghost-btn {
  padding: 12px 20px;
  border-radius: 999px;
  font-weight: 700;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.primary-btn {
  background: linear-gradient(120deg, #22c1c3, #6c63ff);
  color: white;
  box-shadow: 0 12px 24px rgba(79, 70, 229, 0.3);
}

.ghost-btn {
  border: 1px solid #cbd5f5;
  background: white;
  color: #475569;
}

.primary-btn:hover,
.ghost-btn:hover {
  transform: translateY(-2px);
}

.hero-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.hero-badges span {
  background: rgba(255, 255, 255, 0.8);
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 600;
  color: #1e293b;
  box-shadow: 0 8px 16px rgba(15, 23, 42, 0.08);
}

.hero-card {
  background: white;
  border-radius: 24px;
  padding: 24px;
  box-shadow: 0 30px 60px rgba(15, 23, 42, 0.15);
  display: grid;
  gap: 20px;
}

.card-title {
  font-weight: 700;
  font-size: 1.1rem;
}

.card-subtitle {
  color: #64748b;
  margin-top: 6px;
}

.app-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(50px, 1fr));
  gap: 14px;
}

.app-grid button {
  border: none;
  border-radius: 16px;
  padding: 14px;
  font-size: 1.4rem;
  background: #f8fafc;
  box-shadow: inset 0 0 0 1px #e2e8f0;
  cursor: default;
}

.info-card,
.games,
.donate {
  background: white;
  border-radius: 26px;
  padding: 28px;
  box-shadow: 0 20px 40px rgba(15, 23, 42, 0.12);
}

.info-card h2,
.games h2,
.donate h2 {
  font-size: 1.6rem;
  margin-bottom: 16px;
}

.feature-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 12px;
  color: #334155;
}

.feature-list li::before {
  content: "✔";
  color: #22c1c3;
  font-weight: 700;
  margin-right: 10px;
}

.games-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 16px;
}

.games-grid a {
  padding: 14px 18px;
  border-radius: 18px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  font-weight: 600;
  text-align: center;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.games-grid a:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.12);
}

.donate {
  display: grid;
  gap: 18px;
}

.donate-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
  font-weight: 600;
}

.donate-actions a {
  align-self: flex-start;
  padding: 12px 22px;
  border-radius: 999px;
  background: #0ea5e9;
  color: white;
  box-shadow: 0 12px 24px rgba(14, 165, 233, 0.3);
}

.donate-actions p {
  color: #475569;
  font-weight: 500;
}

@media (max-width: 720px) {
  .top-bar {
    flex-direction: column;
    align-items: flex-start;
  }

  .hero-card {
    order: -1;
  }
}

