<template>
  <div class="container">
    <h1 class="title">Your Mom Goes to College</h1>
    <p class="subtitle">The Ultimate Mom Comeback Generator 🎓</p>
    
    <div class="comeback-card">
      <p class="comeback-text">{{ currentComeback }}</p>
    </div>
    
    <div>
      <button class="btn" @click="generateComeback">
        {{ isFirstTime ? 'Generate Comeback!' : 'Another One!' }}
      </button>
      <button class="btn btn-secondary" @click="addToFavorites" v-if="!isFirstTime">
        ❤️ Save This One
      </button>
    </div>
    
    <div class="stats" v-if="!isFirstTime">
      <p>Generated: {{ totalGenerated }} comebacks</p>
      <p>Favorites: {{ favorites.length }}</p>
    </div>
    
    <div class="favorites" v-if="favorites.length > 0">
      <h3>Your Favorite Burns 🔥</h3>
      <div v-for="(fav, index) in favorites" :key="index" class="favorite-item">
        <span>{{ fav }}</span>
        <button class="remove-btn" @click="removeFavorite(index)">×</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      isFirstTime: true,
      currentComeback: "Click the button to unleash your mom's college wisdom!",
      totalGenerated: 0,
      favorites: [],
      comebacks: [
        "Your mom goes to college... and she's getting better grades than you!",
        "Your mom goes to college to study comebacks, and you're her homework!",
        "Your mom goes to college and the professors ask HER for advice!",
        "Your mom goes to college online because even the internet wants her wisdom!",
        "Your mom goes to college and majors in Making You Look Bad!",
        "Your mom goes to college part-time... the other part she's roasting you!",
        "Your mom goes to college and writes her thesis on why you're disappointing!",
        "Your mom goes to college and teaches a masterclass in comebacks!",
        "Your mom goes to college and gets A+ in Verbal Destruction!",
        "Your mom goes to college and the dean calls her 'Professor Savage'!",
        "Your mom goes to college and studies Advanced Burn Techniques!",
        "Your mom goes to college and her final exam is roasting you!",
        "Your mom goes to college and gets a PhD in Putting You In Your Place!",
        "Your mom goes to college and the cafeteria food asks HER for recipes!",
        "Your mom goes to college and becomes the head of the Department of Destruction!",
        "Your mom goes to college and writes her dissertation on your life choices!",
        "Your mom goes to college and the textbooks reference HER comebacks!",
        "Your mom goes to college and graduates Summa Cum Savage!",
        "Your mom goes to college and the football team asks her to coach trash talk!",
        "Your mom goes to college and her SAT score is higher than your self-esteem!",
        "Your mom goes to college and studies Theoretical Physics of How Bad Your Jokes Are!",
        "Your mom goes to college and becomes the president of the Roast Club!",
        "Your mom goes to college and her thesis defense is just her destroying you for 2 hours!",
        "Your mom goes to college and gets scholarship money for being this savage!",
        "Your mom goes to college and the library has a section dedicated to her burns!"
      ]
    }
  },
  methods: {
    generateComeback() {
      const randomIndex = Math.floor(Math.random() * this.comebacks.length);
      this.currentComeback = this.comebacks[randomIndex];
      this.isFirstTime = false;
      this.totalGenerated++;
    },
    addToFavorites() {
      if (!this.favorites.includes(this.currentComeback)) {
        this.favorites.push(this.currentComeback);
        this.saveFavorites();
      }
    },
    removeFavorite(index) {
      this.favorites.splice(index, 1);
      this.saveFavorites();
    },
    saveFavorites() {
      localStorage.setItem('momComebackFavorites', JSON.stringify(this.favorites));
    },
    loadFavorites() {
      const saved = localStorage.getItem('momComebackFavorites');
      if (saved) {
        this.favorites = JSON.parse(saved);
      }
    }
  },
  mounted() {
    this.loadFavorites();
  }
}
</script>