const Game = {
  currentIndex: 0,
  timerValue: 60,
  timerId: null,
  locked: false,
  sessionWrong: 0,

  normalize(value) {
    return String(value ?? "").trim().toLowerCase()
      .replace(/\s+/g, " ")
      .replace(/;$/, "")
      .replace(/\s*([=+\-*\/<>!])\s*/g, "$1");
  },

  start(index = 0) {
    this.currentIndex = Math.max(0, Math.min(index, QUESTIONS.length - 1));
    this.sessionWrong = 0;
    UI.show("game-screen");
    this.renderQuestion();
  },

  renderQuestion() {
    this.stopTimer();
    this.locked = false;
    const q = QUESTIONS[this.currentIndex];
    if (!q) return this.finish();

    UI.el("question-number").textContent = `Soal ${this.currentIndex + 1}/${QUESTIONS.length}`;
    UI.el("question-category").textContent = q.category;
    UI.el("question-type").textContent = q.type;
    UI.el("question-title").textContent = q.title;
    UI.el("question-description").textContent = q.description;
    UI.el("question-code").textContent = q.code || "// Tulis kode sesuai instruksi soal.";
    UI.el("code-container").classList.toggle("hidden", !q.code);
    UI.el("answer-input").value = "";
    UI.el("answer-input").disabled = false;
    UI.el("answer-input").placeholder = q.type.includes("Studi kasus")
      ? "Tulis solusi JavaScript kamu di sini..."
      : "Tulis jawaban di sini...";
    UI.el("input-help").textContent = "Tekan Periksa Jawaban setelah selesai.";
    UI.el("hint-container").textContent = "";
    UI.el("hint-container").classList.add("hidden");
    UI.el("feedback").innerHTML = "";
    UI.el("feedback").className = "feedback hidden";
    UI.el("hint-btn").disabled = false;
    UI.el("check-btn").classList.remove("hidden");
    UI.el("next-btn").classList.add("hidden");
    UI.el("question-progress-fill").style.width = `${((this.currentIndex + 1) / QUESTIONS.length) * 100}%`;
    this.updateScoreDisplay();
    this.startTimer();
  },

  checkAnswer() {
    if (this.locked) return;
    const q = QUESTIONS[this.currentIndex];
    const input = UI.el("answer-input").value;
    if (!input.trim()) {
      UI.showFeedback(false, "Jawaban masih kosong. Coba tulis jawaban terlebih dahulu.");
      return;
    }

    const normalized = this.normalize(input);
    const accepted = q.answers.map(answer => this.normalize(answer));
    const isCorrect = accepted.includes(normalized);

    this.locked = true;
    this.stopTimer();
    UI.el("answer-input").disabled = true;
    UI.el("check-btn").classList.add("hidden");
    UI.el("hint-btn").disabled = true;

    if (isCorrect) {
      Score.addCorrect(q.id);
      UI.showFeedback(true, `Jawaban tepat! +100 XP. ${q.explanation}`);
    } else {
      Score.addWrong();
      this.sessionWrong += 1;
      UI.showFeedback(false, `Belum tepat. Contoh jawaban: ${q.answers[0]}\n\nPembahasan: ${q.explanation}`);
    }

    Storage.save({ ...Score.export(), currentIndex: this.currentIndex });
    this.updateScoreDisplay();
    UI.el("next-btn").textContent = this.currentIndex === QUESTIONS.length - 1 ? "Lihat Hasil" : "Soal Berikutnya";
    UI.el("next-btn").classList.remove("hidden");
  },

  showHint() {
    const q = QUESTIONS[this.currentIndex];
    UI.el("hint-container").textContent = `Petunjuk: ${q.hint}`;
    UI.el("hint-container").classList.remove("hidden");
    UI.el("hint-btn").disabled = true;
  },

  next() {
    if (!this.locked) return;
    if (this.currentIndex >= QUESTIONS.length - 1) return this.finish();
    this.currentIndex += 1;
    Storage.save({ ...Score.export(), currentIndex: this.currentIndex });
    this.renderQuestion();
  },

  startTimer() {
    this.timerValue = 60;
    UI.el("timer").textContent = `${this.timerValue} detik`;
    this.timerId = setInterval(() => {
      this.timerValue -= 1;
      UI.el("timer").textContent = `${this.timerValue} detik`;
      if (this.timerValue <= 0) {
        this.stopTimer();
        if (!this.locked) {
          UI.showFeedback(false, "Waktu habis. Lihat pembahasan, lalu lanjutkan ke soal berikutnya.");
          this.locked = true;
          Score.addWrong();
          this.sessionWrong += 1;
          UI.el("answer-input").disabled = true;
          UI.el("check-btn").classList.add("hidden");
          UI.el("hint-btn").disabled = true;
          UI.el("next-btn").classList.remove("hidden");
          UI.el("next-btn").textContent = this.currentIndex === QUESTIONS.length - 1 ? "Lihat Hasil" : "Soal Berikutnya";
          Storage.save({ ...Score.export(), currentIndex: this.currentIndex });
          this.updateScoreDisplay();
        }
      }
    }, 1000);
  },

  stopTimer() {
    if (this.timerId) clearInterval(this.timerId);
    this.timerId = null;
  },

  updateScoreDisplay() {
    UI.el("game-score").textContent = `${Score.xp} XP`;
  },

  finish() {
    this.stopTimer();
    UI.show("result-screen");
    UI.el("final-score").textContent = `${Score.xp} XP`;
    UI.el("correct-count").textContent = Score.correct;
    UI.el("wrong-count").textContent = Score.wrong;
    UI.el("final-percentage").textContent = `${Score.accuracy()}%`;
    Storage.save({ ...Score.export(), currentIndex: QUESTIONS.length });
  },

  exit() {
    this.stopTimer();
    Storage.save({ ...Score.export(), currentIndex: this.currentIndex });
    UI.show("home-screen");
    UI.updateDashboard();
  },

  restart() {
    this.stopTimer();
    Score.reset();
    Storage.clear();
    this.currentIndex = 0;
    UI.updateDashboard();
    this.start(0);
  }
};

