<template>
  <div class="title">
    <div class="box">
      <h1 id="gold">Gold</h1>
      <span class="amp">&amp;</span>
      <h1 id="silver">Silver</h1>
      <h1 class="calc">Calculator</h1>
    </div>
  </div>

  <div class="container">
    <div class="mb-4">
      <label>Choose the item</label>
      <select v-model="item">
        <option value="gold">Gold</option>
        <option value="silver">Silver</option>
      </select>
    </div>

    <div class="mb-4">
      <label>Choose the size</label>
      <select v-model="size">
        <option value="ounce">Per Ounce</option>
        <option value="gram" :disabled="item === 'silver'">Per Gram</option>
        <option value="kilo">Per Kilogram</option>
      </select>
    </div>

    <div class="mb-4">
      <label>Amount</label>
      <input type="number" min="0" v-model.number="amount" placeholder="Enter amount" />
    </div>

    <div class="mb-4">
      <label>Purity (%)</label>
      <input type="number" min="0" max="100" v-model.number="purity" placeholder="e.g. 92.5" />
    </div>

    <div class="mb-4">
      <label>Design / Labor Charge (PHP)</label>
      <input type="number" min="0" v-model.number="laborCharge" placeholder="Enter charge" />
    </div>

    <div class="mb-4">
      <button @click="calculate">Calculate</button>
    </div>

    <div class="mb-4">
      <label>Result in PHP</label>
      <div class="input-wrapper">
        <span class="prefix">₱</span>
        <input type="text" :value="formattedResult" readonly />
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'GoldSilverCalc',

  data() {
    return {
      item: 'gold',
      size: 'ounce',
      amount: 0,
      purity: 100,
      laborCharge: 0,
      result: 0
    }
  },

  methods: {
    sanitize(value) {
      return Math.max(0, Number(value) || 0)
    },

    calculate() {
      const rates = {
        gold: {
          ounce: 305558.5,
          gram: 9827.35,
          kilo: 9827345.97
        },
        silver: {
          ounce: 6665.61,
          kilo: 214304.45
        }
      }

      // Sanitize inputs
      const amount = this.sanitize(this.amount)
      const purity = Math.min(this.sanitize(this.purity), 100)
      const laborCharge = this.sanitize(this.laborCharge)

      const rate = rates[this.item]?.[this.size]
      if (!rate || amount === 0) {
        this.result = 0
        return
      }

      let total = rate * amount
      total *= purity / 100
      total += laborCharge
      total *= 1.12 // 12% tax

      this.result = total
    }
  },

  computed: {
    formattedResult() {
      // Format number with commas and two decimals
      return this.result.toLocaleString('en-PH', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2
      })
    }
  },

  watch: {
    // Auto-correct if "gram" is selected with silver
    item(newItem) {
      if (newItem === 'silver' && this.size === 'gram') {
        this.size = 'ounce'
      }
    },

    // Prevent negative numbers
    amount(val) {
      if (val < 0) this.amount = 0
    },
    purity(val) {
      if (val < 0) this.purity = 0
      if (val > 100) this.purity = 100
    },
    laborCharge(val) {
      if (val < 0) this.laborCharge = 0
    }
  }
}
</script>

<style scoped>
#gold {
  font-size: 2.2rem;
  color: #D4AF37;
}

#silver {
  font-size: 2.2rem;
  color: #A8A9AD;
}

.title {
  display: flex;
  justify-content: center;
  margin-bottom: 1.5rem;
}

.box {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 0.6rem;
  max-width: 600px;
  text-align: center;
}

.box h1 {
  font-size: 2rem;
  font-weight: 1000;
  margin: 0;
}

#gold {
  color: #d4af37; /* gold color */
}

#silver {
  color: #9ca3af; /* silver color */
}

.amp {
  font-size: 2rem;
  font-weight: 700;
}

.calc {
  width: 100%;
  font-size: 1.5rem;
  margin-top: 0.3rem;
  color: #111827;
}

.container {
  max-width: 420px;
  margin: 2rem auto;
  padding: 1.5rem;
  border: 2px solid #000;
  border-radius: 0.75rem;
  background-color: #f9f9f9;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

.mb-4 {
  margin-bottom: 1rem;
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 600;
  margin-bottom: 0.4rem;
}

select,
input {
  padding: 0.5rem 0.6rem;
  border: 1px solid #ccc;
  border-radius: 0.4rem;
  font-size: 0.95rem;
}

select:focus,
input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.2);
}

button {
  padding: 0.6rem;
  background-color: #2563eb;
  color: #fff;
  border: none;
  border-radius: 0.4rem;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

button:hover {
  background-color: #1e40af;
}

input[readonly] {
  background-color: #e5e7eb;
  font-weight: bold;
}

.input-wrapper {
  position: relative;
  display: inline-block;
  width: 100%;
}

.input-wrapper .prefix {
  position: absolute;
  left: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  font-weight: bold;
  color: #111;
  pointer-events: none;
}

.input-wrapper input {
  padding-left: 1.8rem; /* space for ₱ */
  width: 100%;
  box-sizing: border-box;
}
</style>
