const Score = {
  xp: 0,
  correct: 0,
  wrong: 0,
  answered: [],
  addCorrect(questionId) {
    if (!this.answered.includes(questionId)) {
      this.answered.push(questionId);
      this.correct += 1;
      this.xp += 100;
    }
  },
  addWrong() { this.wrong += 1; },
  level() { return Math.floor(this.xp / 500) + 1; },
  accuracy() {
    const total = this.correct + this.wrong;
    return total ? Math.round((this.correct / total) * 100) : 0;
  },
  reset() {
    this.xp = 0; this.correct = 0; this.wrong = 0; this.answered = [];
  },
  load(data) {
    this.xp = data?.xp || 0;
    this.correct = data?.correct || 0;
    this.wrong = data?.wrong || 0;
    this.answered = Array.isArray(data?.answered) ? data.answered : [];
  },
  export() {
    return { xp: this.xp, correct: this.correct, wrong: this.wrong, answered: this.answered };
  }
};

