<template>
  <div class="calc">
    <h1>FeeFix</h1>
    <p class="subtitle">Nuxt 3 · Vue 3 · SSR · compare payment fees before you send</p>

    <div class="card">
      <label for="amount">Amount to receive (₦)</label>
      <input
        id="amount"
        v-model.number="amount"
        type="number"
        min="0"
        placeholder="e.g. 250000"
        @input="recalc"
      />

      <div class="rows">
        <div v-for="p in providers" :key="p.name" class="row" :class="{ best: p.isBest }">
          <div>
            <strong>{{ p.name }}</strong>
            <span class="rate">{{ p.rateText }}</span>
          </div>
          <div class="nums">
            <span class="fee">Fee: ₦{{ p.fee.toLocaleString() }}</span>
            <span class="net">You get: ₦{{ p.net.toLocaleString() }}</span>
          </div>
          <span v-if="p.isBest" class="flag">BEST</span>
        </div>
      </div>

      <p class="note">
        {{ amount > 0 ? 'Compute runs with computed() on the server and client (hydration demo).' : 'Enter an amount to compare.' }}
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
const amount = ref(0)

// real-ish Nigerian payment fee schedules (Dec 2026)
const PAYSTACK_PCT = 0.015
const PAYSTACK_FLAT = 100 // 1.5% + ₦100
const FLUTTERWAVE_PCT = 0.014
const FLUTTERWAVE_FLAT = 0 // 1.4% local
const MONNIFY_PCT = 0.015
const MONNIFY_FLAT = 20 // 1.5% + ₦20
const TRANSFER_FLAT = 10 // bank transfer: ₦10 flat (most banks)

const providers = computed(() => {
  const a = amount.value || 0
  const rows = [
    { name: 'Paystack', rateText: '1.5% + ₦100', fee: a * PAYSTACK_PCT + PAYSTACK_FLAT, net: 0 },
    { name: 'Flutterwave', rateText: '1.4%', fee: a * FLUTTERWAVE_PCT + FLUTTERWAVE_FLAT, net: 0 },
    { name: 'Monnify', rateText: '1.5% + ₦20', fee: a * MONNIFY_PCT + MONNIFY_FLAT, net: 0 },
    { name: 'Bank transfer', rateText: '₦10 flat', fee: TRANSFER_FLAT, net: 0 },
  ]
  for (const r of rows) r.net = a - r.fee
  const best = Math.min(...rows.map((r) => r.fee))
  return rows.map((r) => ({ ...r, isBest: a > 0 && r.fee === best }))
})

function recalc() {
  // reactive via v-model; presence here also demonstrates an event handler
}
</script>

<style>
:root {
  color-scheme: light;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #fafaf6;
  color: #1f2937;
}

.calc {
  max-width: 640px;
  margin: 0 auto;
  padding: 3rem 1.5rem;
}

h1 {
  font-size: 2.2rem;
  margin: 0 0 0.25rem;
  letter-spacing: -0.03em;
}

.subtitle {
  color: #6b7280;
  margin: 0 0 2rem;
}

.card {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 14px;
  padding: 1.5rem;
}

label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.5rem;
  font-size: 0.95rem;
}

input {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 1.1rem;
  font-family: inherit;
  margin-bottom: 1.25rem;
}

.rows {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 14px;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  position: relative;
}

.row.best {
  border-color: #4f46e5;
  background: #eef2ff;
}

.rate {
  display: block;
  color: #6b7280;
  font-size: 0.85rem;
}

.nums {
  text-align: right;
  font-size: 0.9rem;
}

.fee { display: block; color: #b91c1c; }
.net { display: block; color: #047857; font-weight: 700; }

.flag {
  position: absolute;
  top: -0.6rem;
  right: 12px;
  background: #4f46e5;
  color: #fff;
  font-size: 0.65rem;
  font-weight: 700;
  padding: 2px 8px;
  border-radius: 999px;
  letter-spacing: 0.05em;
}

.note {
  color: #9ca3af;
  font-size: 0.85rem;
  margin-top: 1.25rem;
}
</style>