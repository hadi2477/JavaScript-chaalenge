const Storage = {
  key: "javascriptChallengeProgress_v1",
  save(data) {
    try { localStorage.setItem(this.key, JSON.stringify(data)); }
    catch (error) { console.warn("Progres tidak dapat disimpan:", error); }
  },
  load() {
    try {
      const raw = localStorage.getItem(this.key);
      return raw ? JSON.parse(raw) : null;
    } catch (error) {
      console.warn("Data progres tidak dapat dibaca:", error);
      return null;
    }
  },
  clear() {
    try { localStorage.removeItem(this.key); }
    catch (error) { console.warn("Data progres tidak dapat dihapus:", error); }
  }
};

