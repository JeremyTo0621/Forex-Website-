<template>
  <div class="app">
    <h1>Forex Rates Table</h1>

    <table border="1" cellpadding="6">
      <thead>
        <tr>
          <th>Currency</th>
          <th>Original</th>
          <th>Adjusted (+10.0002)</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(value, currency) in originalRates" :key="currency">
          <td>{{ currency }}</td>
          <td
            :style="getCellStyle(currency, value)"
          >
            {{ value }}
          </td>
          <td
            :style="getCellStyle(currency, adjustedRates[currency])"
          >
            {{ adjustedRates[currency] }}
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue"

const API_KEY = "WdJXBI4WSbTmDHPjXI8bRajkbC1YB4iv"
const originalRates = ref({})
const adjustedRates = ref({})

// check if number is even
function isEven(num) {
  return Math.floor(num) % 2 === 0
}

// return style for table cells
function getCellStyle(currency, value) {
  if (currency === "HKD" || isEven(value)) {
    return { border: "2px solid red" }
  }
  return {}
}

onMounted(async () => {
  try {
    const response = await fetch("https://api.apilayer.com/fixer/latest", {
      headers: { apikey: API_KEY },
    })
    const data = await response.json()

    originalRates.value = data.rates
    adjustedRates.value = Object.fromEntries(
      Object.entries(data.rates).map(([k, v]) => [k, v + 10.0002])
    )
  } catch (err) {
    console.error("Error fetching rates:", err)
  }
})
</script>

<style scoped>
.app {
  font-family: Arial, sans-serif;
  margin: 20px;
}
table {
  border-collapse: collapse;
}
th {
  background: #696969;
}
</style>
