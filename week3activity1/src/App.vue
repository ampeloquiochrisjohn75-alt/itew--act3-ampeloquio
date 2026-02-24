<script setup>
import { ref, computed, watch } from 'vue'

const metal = ref('gold')

// Gold: karat (24-based). Silver: purity in ‰ or percent (e.g. 925 = 92.5%).
const useKarat = ref(true)
const goldKarat = ref(24)
const silverPurity = ref(925)

const grams = ref(1)
const pricePerGram = ref(3200) // default PHP per gram (editable)
const makingCharge = ref(0)
const makingChargePerGram = ref(true)
const taxRate = ref(0.12)

// Update sensible defaults when metal changes
watch(metal, (m) => {
  if (m === 'gold') {
    pricePerGram.value = 3200
    useKarat.value = true
    goldKarat.value = 24
  } else {
    pricePerGram.value = 50
    useKarat.value = false
    silverPurity.value = 925
  }
})

const purityFactor = computed(() => {
  if (metal.value === 'gold') {
    return Math.max(0, Math.min(1, (Number(goldKarat.value) || 0) / 24))
  }
  // silver purity provided as per-mille (e.g. 925) or percent (e.g. 92.5)
  const p = Number(silverPurity.value) || 0
  if (p > 1 && p <= 1000) {
    // assume per-mille like 925 => 0.925
    return p > 100 ? p / 1000 : p / 100
  }
  return Math.max(0, Math.min(1, p / 100))
})

const metalPrice = computed(() => {
  return round2(Number(pricePerGram.value || 0) * Number(grams.value || 0) * purityFactor.value)
})

const makingChargeTotal = computed(() => {
  const mc = Number(makingCharge.value || 0)
  return makingChargePerGram.value ? round2(mc * Number(grams.value || 0)) : round2(mc)
})

const tax = computed(() => round2((metalPrice.value + makingChargeTotal.value) * Number(taxRate.value || 0)))

const total = computed(() => round2(metalPrice.value + makingChargeTotal.value + tax.value))

function round2(v) { return Math.round(v * 100) / 100 }

function formatPHP(v) { return '₱ ' + Number(v || 0).toLocaleString(undefined, {minimumFractionDigits:2, maximumFractionDigits:2}) }
</script>

<template>
  <div class="calculator">
    <h1>Gold & Silver Price Calculator</h1>

    <div class="row">
      <label>Metal</label>
      <select v-model="metal">
        <option value="gold">Gold</option>
        <option value="silver">Silver</option>
      </select>
    </div>

    <div class="row" v-if="metal === 'gold'">
      <label>Purity (Karat)</label>
      <select v-model.number="goldKarat">
        <option :value="24">24K</option>
        <option :value="22">22K</option>
        <option :value="18">18K</option>
        <option :value="14">14K</option>
        <option :value="10">10K</option>
      </select>
    </div>

    <div class="row" v-if="metal === 'silver'">
      <label>Purity (per-mille)</label>
      <input type="number" v-model.number="silverPurity" />
      <small>e.g. 925 for 92.5%</small>
    </div>

    <div class="row">
      <label>Grams</label>
      <input type="number" min="0" step="0.01" v-model.number="grams" />
    </div>

    <div class="row">
      <label>Market Price / gram (PHP)</label>
      <input type="number" min="0" step="0.01" v-model.number="pricePerGram" />
    </div>

    <div class="row">
      <label>Making / Designing Charge</label>
      <input type="number" min="0" step="0.01" v-model.number="makingCharge" />
      <label class="inline">
        <input type="checkbox" v-model="makingChargePerGram" /> per gram
      </label>
    </div>

    <div class="row">
      <label>Tax rate</label>
      <input type="number" step="0.01" v-model.number="taxRate" />
      <small>default 0.12 = 12%</small>
    </div>

    <section class="results">
      <h2>Breakdown</h2>
      <div class="line"><span>Metal price</span><span>{{ formatPHP(metalPrice) }}</span></div>
      <div class="line"><span>Making charge</span><span>{{ formatPHP(makingChargeTotal) }}</span></div>
      <div class="line"><span>Tax ({{ (taxRate*100).toFixed(2) }}%)</span><span>{{ formatPHP(tax) }}</span></div>
      <div class="line total"><span>Total</span><span>{{ formatPHP(total) }}</span></div>
    </section>
  </div>
</template>

<style scoped>
.calculator{
  max-width:680px;
  margin:40px auto;
  padding:24px 26px;
  border-radius:16px;
  background: linear-gradient(135deg, #0f172a, #1e293b);
  color:#e5e7eb;
  box-shadow:0 20px 40px rgba(0,0,0,.35);
  font-family: 'Inter', system-ui, sans-serif;
}

h1{
  font-size:1.5rem;
  margin-bottom:18px;
  text-align:center;
  color:#fbbf24;
  letter-spacing:.5px;
}

.row{
  display:flex;
  align-items:center;
  gap:10px;
  margin:12px 0;
}

.row label{
  width:180px;
  font-weight:500;
  color:#cbd5f5;
}

.row input[type=number],
.row select{
  flex:1;
  padding:10px 12px;
  border-radius:8px;
  border:1px solid #334155;
  background:#020617;
  color:#f8fafc;
  outline:none;
  transition:.2s;
}

.row input:focus,
.row select:focus{
  border-color:#fbbf24;
  box-shadow:0 0 0 2px rgba(251,191,36,.25);
}

.row .inline{
  display:flex;
  align-items:center;
  gap:6px;
  margin-left:8px;
  font-size:.9rem;
  color:#e2e8f0;
}

.results{
  margin-top:22px;
  padding:16px;
  border-radius:12px;
  background:rgba(255,255,255,.04);
  border:1px solid rgba(255,255,255,.08);
}

.results h2{
  font-size:1.1rem;
  margin-bottom:10px;
  color:#38bdf8;
}

.line{
  display:flex;
  justify-content:space-between;
  padding:6px 0;
  border-bottom:1px dashed rgba(255,255,255,.1);
}

.line:last-child{
  border-bottom:none;
}

.line.total{
  font-size:1.1rem;
  font-weight:700;
  color:#22c55e;
  padding-top:10px;
}

small{
  color:#94a3b8;
  font-size:.8rem;
}

</style>
