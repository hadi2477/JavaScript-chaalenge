const UI = {
  el(id) { return document.getElementById(id); },
  show(screenId) {
    ["home-screen", "game-screen", "result-screen"].forEach(id => {
      this.el(id).classList.toggle("hidden", id !== screenId);
    });
  },
  showFeedback(correct, message) {
    const box = this.el("feedback");
    box.className = `feedback ${correct ? "feedback-correct" : "feedback-wrong"}`;
    const title = correct ? "✓ Benar!" : "✕ Belum tepat";
    const heading = document.createElement("strong");
    heading.textContent = title;
    const content = document.createElement("div");
    content.textContent = message;
    box.replaceChildren(heading, content);
    box.classList.remove("hidden");
  },
  updateDashboard() {
    this.el("total-score").textContent = Score.xp;
    this.el("completed-count").textContent = `${Score.correct}/100`;
    this.el("player-level").textContent = Score.level();
    const percent = Math.round((Score.correct / QUESTIONS.length) * 100);
    this.el("progress-fill").style.width = `${percent}%`;
    this.el("progress-text").textContent = `${percent}%`;
    this.el("progress-detail").textContent = `${Score.correct} dari 100 soal dijawab benar`;
    const saved = Storage.load();
    this.el("continue-btn").classList.toggle("hidden", !saved || saved.currentIndex >= QUESTIONS.length);
  },
  renderCategories() {
    const container = this.el("category-list");
    const names = [...new Set(QUESTIONS.map(q => q.category))];
    container.innerHTML = "";
    names.forEach(name => {
      const count = QUESTIONS.filter(q => q.category === name).length;
      const item = document.createElement("div");
      item.className = "category-item";
      const title = document.createElement("span");
      title.textContent = name;
      const total = document.createElement("span");
      total.textContent = `${count} soal`;
      item.append(title, total);
      container.appendChild(item);
    });
  },
  init() {
    const saved = Storage.load();
    if (saved) Score.load(saved);
    this.renderCategories();
    this.updateDashboard();

    this.el("start-btn").addEventListener("click", () => {
      Score.reset();
      Storage.clear();
      this.updateDashboard();
      Game.start(0);
    });

    this.el("continue-btn").addEventListener("click", () => {
      const progress = Storage.load();
      if (progress) {
        Score.load(progress);
        Game.start(progress.currentIndex || 0);
      }
    });

    this.el("check-btn").addEventListener("click", () => Game.checkAnswer());
    this.el("next-btn").addEventListener("click", () => Game.next());
    this.el("hint-btn").addEventListener("click", () => Game.showHint());
    this.el("exit-btn").addEventListener("click", () => Game.exit());
    this.el("restart-btn").addEventListener("click", () => Game.restart());
    this.el("home-btn").addEventListener("click", () => {
      this.show("home-screen");
      this.updateDashboard();
    });
  }
};

document.addEventListener("DOMContentLoaded", () => UI.init());

