<script setup lang="ts">
import type { InvestmentResult } from "../types/investments";
import { computed } from "vue";
import "./InvestmentTable.scss";

const props = defineProps<{
  result: InvestmentResult
}>()

const formatCurrency = (value: number | null | undefined) => {
  const safeValue = value === null || value == undefined || Number.isNaN(value) ? 0 : value;

  return new Intl.NumberFormat("pt-BR", {
    style: "currency",
    currency: "BRL"
  }).format(safeValue)
}

const rows = computed(() => {
  if (!props.result) return []

  const { initialValue, anualProfitability, years, interestType } = props.result;
  const rate = anualProfitability / 100;

  return Array.from({ length: years + 1}, (_, year) => {
    const value = interestType === "simple" ? initialValue * (1 + rate * year) : initialValue * Math.pow(1 + rate, year)
    return { year, value, profit: value - initialValue }
  });
});
</script>

<template>
  <div class="investment-table">
    <div class="investment-table__header">
      <div>
        <h2>Projeção do investimento</h2>
        <p>Veja como o seu patrimônio pode evoluir ao longo dos anos</p>
      </div>
    </div>

    <div class="investment-table__wrapper">
      <table>
        <thead>
          <tr>
            <th>Ano</th>
            <th>Patrimônio</th>
            <th>Rendimento acumulado</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="row in rows" :key="row.year" :class="{ 'is-final': row.year === props.result.years }">
            <td>{{ row.year === 0 ? "Inicial" : `${row.year}º ano` }}</td>
            <td>{{ formatCurrency(row.value)}}</td>
            <td>{{ formatCurrency(row.profit)}}</td>
          </tr>
        </tbody>
      </table>
    </div>
    
  </div>
</template>