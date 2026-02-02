
<template>
  <div class="app">
    <header class="header">
      <h1> Goldlytics — Smart Gold. Clear Value.</h1>
      <p class="tagline">From Karats to Clarity</p>
    </header>

    <div class="container">

      <!-- REGISTRATION -->
      <div v-if="!isRegistered" class="card">
        <h2>Client Registration</h2>
        <form @submit.prevent="registerUser" class="form">
          <div class="form-group">
            <label for="name">Full Name</label>
            <input id="name" v-model="register.name" placeholder="Enter your full name" required />
          </div>
          <div class="form-group">
            <label for="email">Email Address</label>
            <input id="email" type="email" v-model="register.email" placeholder="Enter your email" required />
          </div>
          <div class="form-group">
            <label for="password">Password</label>
            <input id="password" type="password" v-model="register.password" placeholder="Create a password" required />
          </div>
          <button type="submit" class="btn-primary">Register Account</button>
        </form>
      </div>

      <!-- LOGIN -->
      <div v-else-if="isRegistered && !isLoggedIn" class="card">
        <h2>Client Login</h2>
        <form @submit.prevent="loginUser" class="form">
          <div class="form-group">
            <label for="login-email">Email Address</label>
            <input id="login-email" type="email" v-model="login.email" placeholder="Enter your email" required />
          </div>
          <div class="form-group">
            <label for="login-password">Password</label>
            <input id="login-password" type="password" v-model="login.password" placeholder="Enter your password" required />
          </div>
          <button type="submit" class="btn-primary">Login</button>
        </form>
      </div>

      <!-- GOLD CALCULATOR -->
      <div v-else class="card">
        <h2>Gold Price Calculator</h2>

        <!-- KARAT SELECTION -->
        <div class="form-group">
          <label>Gold Karat</label>
          <div class="karat-buttons">
            <button
              v-for="k in karats"
              :key="k.value"
              type="button"
              :class="['karat-btn', { active: karat === k.value }]"
              @click="selectKarat(k.value)"
            >
              {{ k.label }}
            </button>
          </div>
        </div>

        <!-- GOLD RATE -->
        <div class="form-group">
          <label for="goldRate">Gold Rate (PHP per gram)</label>
          <input id="goldRate" type="number" v-model.number="goldRate" readonly />
        </div>

        <!-- GRAMS -->
        <div class="form-group">
          <label for="grams">Weight (grams)</label>
          <input id="grams" type="number" v-model.number="grams" placeholder="Enter weight" required />
        </div>

        <!-- MAKING CHARGE -->
        <div class="form-group">
          <label for="makingCharge">Making Charge (PHP)</label>
          <input id="makingCharge" type="number" v-model.number="makingCharge" placeholder="Enter making charge" />
        </div>

        <button @click="calculate" class="btn-primary">Calculate Price</button>

        <!-- RESULT -->
        <div v-if="totalPrice > 0" class="result">
          <h3>Price Breakdown</h3>
          <div class="result-item"><span>Base Price:</span><span>₱{{ basePrice.toFixed(2) }}</span></div>
          <div class="result-item"><span>Making Charge:</span><span>₱{{ makingCharge.toFixed(2) }}</span></div>
          <div class="result-item"><span>Subtotal:</span><span>₱{{ (basePrice + makingCharge).toFixed(2) }}</span></div>
          <div class="result-item"><span>VAT (12%):</span><span>₱{{ vat.toFixed(2) }}</span></div>
          <div class="result-total"><span>Total Price:</span><span>₱{{ totalPrice.toFixed(2) }}</span></div>
        </div>

        <button @click="logout" class="btn-secondary">Logout</button>
      </div>

    </div>

    <footer class="footer">
      <p>&copy; 2026 Goldlytics. All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: "GoldCalculator",
  data() {
    return {
      isRegistered: false,
      isLoggedIn: false,
      register: { name: "", email: "", password: "" },
      login: { email: "", password: "" },
      karats: [
        { label: "24K", value: 1.0 },
        { label: "22K", value: 0.9167 },
        { label: "21K", value: 0.875 },
        { label: "18K", value: 0.75 },
        { label: "14K", value: 0.5833 },
        { label: "10K", value: 0.4167 },
        { label: "8K", value: 0.3333 }
      ],
      goldRates: {
        "24K": 9939,
        "22K": 9110,
        "21K": 8690,
        "18K": 7450,
        "14K": 5800,
        "10K": 4200,
        "8K": 3350
      },
      karat: 1.0,
      goldRate: 9939,
      grams: 0,
      makingCharge: 0,
      basePrice: 0,
      vat: 0,
      totalPrice: 0
    };
  },
  mounted() {
    if (localStorage.getItem("registered")) this.isRegistered = true;
    if (localStorage.getItem("loggedIn")) this.isLoggedIn = true;
  },
  methods: {
    // REGISTER
    registerUser() {
      if (!this.register.name || !this.register.email || !this.register.password) {
        alert("Please complete registration.");
        return;
      }
      this.isRegistered = true;
      localStorage.setItem("registered", "true");
      localStorage.setItem("userEmail", this.register.email);
      localStorage.setItem("userPassword", this.register.password);
    },
    // LOGIN
    loginUser() {
      const storedEmail = localStorage.getItem("userEmail");
      const storedPassword = localStorage.getItem("userPassword");
      if (this.login.email === storedEmail && this.login.password === storedPassword) {
        this.isLoggedIn = true;
        localStorage.setItem("loggedIn", "true");
      } else {
        alert("Invalid email or password.");
      }
    },
    // SELECT KARAT AND UPDATE GOLD RATE
    selectKarat(value) {
      this.karat = value;
      const karatLabel = this.karats.find(k => k.value === value).label;
      this.goldRate = this.goldRates[karatLabel];
    },
    // CALCULATE GOLD PRICE
    calculate() {
      if (this.grams <= 0) {
        alert("Enter valid grams.");
        return;
      }
      this.basePrice = this.goldRate * this.grams;
      const subtotal = this.basePrice + this.makingCharge;
      this.vat = subtotal * 0.12;
      this.totalPrice = subtotal + this.vat;
    },
    // LOGOUT
    logout() {
      localStorage.removeItem("loggedIn");
      this.isLoggedIn = false;
      this.totalPrice = 0;
    }
  }
};
</script>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f5dc, #e6e6fa);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
}
.header { text-align: center; padding: 30px 20px; background: linear-gradient(135deg, #ffd700, #000000); flex-shrink: 0; }
.header h1 { color: #daa520; font-size: 2.5rem; margin: 0; }
.tagline { color: #daa520; font-style: italic; margin: 10px 0 0 0; }

.container { display: flex; justify-content: center; align-items: center; flex: 1; padding: 40px 20px; width: 100%; }

.card { background: #fffacd; padding: 40px; border-radius: 15px; width: 100%; max-width: 600px; box-shadow: 0 15px 35px rgba(255,215,0,0.2); border: 1px solid #daa520; }

.karat-buttons { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; }
.karat-btn { padding: 10px 15px; border: 2px solid #daa520; background: #fffacd; color: #daa520; border-radius: 8px; font-weight: 500; cursor: pointer; transition: all 0.3s ease; }
.karat-btn.active { background: #ffd700; color: white; border-color: #daa520; }
.karat-btn:hover { background: #daa520; color: white; }

.form-group { margin-bottom: 20px; }
.form-group input { width: 100%; padding: 12px; border: 2px solid #d4d110; border-radius: 8px; font-size: 1rem; }
.form-group input:focus { outline: none; border-color: #cfbc11; }

.btn-primary { background: linear-gradient(135deg, #ffd700, #daa520); color: white; border: none; padding: 15px; border-radius: 8px; font-weight: 600; cursor: pointer; }
.btn-primary:hover { background: linear-gradient(135deg, #daa520, #ffd700); }
.btn-secondary { background: #f0f0f0; color: #666; border: 2px solid #ddd; padding: 12px; border-radius: 8px; cursor: pointer; margin-top: 20px; }
.btn-secondary:hover { background: #e0e0e0; }

.result { margin-top: 30px; background: linear-gradient(135deg, #f0e68c, #ffd700); padding: 20px; border-radius: 10px; border: 1px solid #daa520; }
.result h3 { color: #c5d119; margin-bottom: 15px; text-align: center; }
.result-item, .result-total { display: flex; justify-content: space-between; margin-bottom: 8px; }
.result-total { font-weight: bold; font-size: 1.1rem; color: #474639; margin-top: 10px; }
.footer { text-align: center; padding: 20px; color: #666; font-size: 0.9rem; flex-shrink: 0; background: rgba(0,0,0,0.05); }
</style>


