<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>

    <div v-else-if="orderSuccess" class="success-banner">
      <div class="success-text">
        {{ t('restocking.orderSuccess', { orderNumber: submittedOrderNumber }) }}
      </div>
      <button class="btn-secondary" @click="resetSuccess">
        {{ t('restocking.placeAnother') }}
      </button>
    </div>

    <div v-else>
      <!-- Budget card -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budget') }}</h3>
          <div class="budget-display">
            <span class="budget-used">{{ currencySymbol }}{{ Math.round(usedBudget).toLocaleString() }}</span>
            <span class="budget-sep"> / </span>
            <span class="budget-total">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
          </div>
        </div>
        <div class="slider-row">
          <span class="slider-label">{{ currencySymbol }}0</span>
          <input type="range" v-model.number="budget" min="0" max="50000" step="500" class="budget-slider" />
          <span class="slider-label slider-label-right">{{ currencySymbol }}50,000</span>
        </div>
        <div class="budget-bar-track">
          <div class="budget-bar-fill" :style="{ width: budgetUsedPercent + '%' }" :class="{ 'over-budget': isOverBudget }"></div>
        </div>
        <div class="budget-meta">
          {{ t('restocking.budgetRemaining') }}: <strong>{{ currencySymbol }}{{ Math.round(remainingBudget).toLocaleString() }}</strong>
          <span v-if="isOverBudget" class="budget-warning">&nbsp;— {{ t('restocking.overBudget') }}</span>
        </div>
      </div>

      <!-- Recommendations table card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }} ({{ recommendationRows.length }})</h3>
          <span class="card-subtitle">{{ t('restocking.sortedByGap') }}</span>
        </div>

        <div v-if="recommendationRows.length === 0" class="no-recommendations">
          {{ t('restocking.noRecommendations') }}
        </div>
        <div v-else class="table-container">
          <table class="restocking-table">
            <thead>
              <tr>
                <th class="col-select"></th>
                <th class="col-sku">{{ t('demand.table.sku') }}</th>
                <th class="col-name">{{ t('demand.table.itemName') }}</th>
                <th class="col-gap">{{ t('restocking.table.demandGap') }}</th>
                <th class="col-cost">{{ t('inventory.table.unitCost') }}</th>
                <th class="col-qty">{{ t('restocking.table.orderQty') }}</th>
                <th class="col-total">{{ t('restocking.table.lineCost') }}</th>
                <th class="col-status">{{ t('restocking.table.status') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="row in recommendationRows" :key="row.sku" :class="{ 'row-selected': row.selected, 'row-excluded': !row.selected }">
                <td><input type="checkbox" v-model="row.selected" /></td>
                <td><strong>{{ row.sku }}</strong></td>
                <td>
                  {{ row.name }}
                  <span v-if="row.isEstimated" class="estimated-marker" :title="t('restocking.estimatedCost')">*</span>
                </td>
                <td><span class="gap-badge">+{{ row.demandGap }}</span></td>
                <td>{{ currencySymbol }}{{ row.unitCost.toFixed(2) }}</td>
                <td>
                  <input type="number" v-model.number="row.quantity" min="1" class="qty-input" />
                </td>
                <td><strong>{{ currencySymbol }}{{ Math.round(row.quantity * row.unitCost).toLocaleString() }}</strong></td>
                <td>
                  <span :class="['badge', row.selected ? 'success' : 'danger']">
                    {{ row.selected ? t('restocking.withinBudget') : t('restocking.exceeds') }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="hasEstimatedRows" class="estimated-note">
          {{ t('restocking.estimatedCost') }}
        </div>

        <div class="order-footer">
          <div class="order-summary">
            {{ t('restocking.selectedItems', { count: selectedItems.length }) }}
            &mdash; {{ t('restocking.totalCost') }}: {{ currencySymbol }}{{ Math.round(usedBudget).toLocaleString() }}
          </div>
          <button class="btn-place-order" :disabled="selectedItems.length === 0 || submitting" @click="placeOrder">
            <span v-if="submitting">{{ t('common.loading') }}</span>
            <span v-else>{{ t('restocking.placeOrder') }}</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const loading = ref(true)
    const error = ref(null)
    const budget = ref(20000)
    const submitting = ref(false)
    const orderSuccess = ref(false)
    const submittedOrderNumber = ref('')
    const recommendationRows = ref([])

    // Build rows by joining demand forecasts with inventory on SKU/name
    const buildRecommendationRows = (forecasts, inventory) => {
      const invBySku = {}
      const invByName = {}
      inventory.forEach(i => {
        invBySku[i.sku] = i
        invByName[i.name.toLowerCase()] = i
      })

      // Fallback cost when no inventory match exists
      const avgCost = inventory.length
        ? inventory.reduce((sum, i) => sum + i.unit_cost, 0) / inventory.length
        : 100

      const rows = forecasts
        .map(f => {
          const gap = f.forecasted_demand - f.current_demand
          const invItem = invBySku[f.item_sku] || invByName[f.item_name.toLowerCase()] || null
          const unitCost = invItem ? invItem.unit_cost : avgCost
          return {
            sku: f.item_sku,
            name: f.item_name,
            demandGap: gap,
            unitCost,
            quantity: gap,
            selected: false,
            isEstimated: !invItem
          }
        })
        .filter(r => r.demandGap > 0)
        .sort((a, b) => b.demandGap - a.demandGap)

      recommendationRows.value = rows
      applyBudgetSelection()
    }

    // Greedy selection: iterate ranked rows and select as many as budget allows
    const applyBudgetSelection = () => {
      let remaining = budget.value
      for (const row of recommendationRows.value) {
        const lineCost = row.quantity * row.unitCost
        if (lineCost <= remaining) {
          row.selected = true
          remaining -= lineCost
        } else {
          const partial = Math.floor(remaining / row.unitCost)
          if (partial >= 1) {
            row.quantity = partial
            row.selected = true
            remaining = 0
          } else {
            row.selected = false
          }
        }
      }
    }

    watch(budget, applyBudgetSelection)

    const selectedItems = computed(() => recommendationRows.value.filter(r => r.selected))
    const hasEstimatedRows = computed(() => recommendationRows.value.some(r => r.isEstimated))

    const usedBudget = computed(() =>
      selectedItems.value.reduce((sum, r) => sum + r.quantity * r.unitCost, 0)
    )
    const remainingBudget = computed(() => budget.value - usedBudget.value)
    const budgetUsedPercent = computed(() =>
      Math.min((usedBudget.value / Math.max(budget.value, 1)) * 100, 100)
    )
    const isOverBudget = computed(() => usedBudget.value > budget.value)

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({})
        ])
        buildRecommendationRows(forecasts, inventory)
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      try {
        const payload = selectedItems.value.map(r => ({
          sku: r.sku,
          name: r.name,
          quantity: r.quantity,
          unit_cost: r.unitCost
        }))
        const result = await api.submitRestockingOrder(payload)
        submittedOrderNumber.value = result.order_number
        orderSuccess.value = true
      } catch (err) {
        error.value = 'Failed to place restocking order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    const resetSuccess = () => {
      orderSuccess.value = false
      submittedOrderNumber.value = ''
      applyBudgetSelection()
    }

    onMounted(loadData)

    return {
      t,
      currencySymbol,
      loading,
      error,
      budget,
      submitting,
      orderSuccess,
      submittedOrderNumber,
      recommendationRows,
      selectedItems,
      hasEstimatedRows,
      usedBudget,
      remainingBudget,
      budgetUsedPercent,
      isOverBudget,
      placeOrder,
      resetSuccess
    }
  }
}
</script>

<style scoped>
.budget-card .card-header {
  align-items: flex-start;
}

.budget-display {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-used { color: #2563eb; }
.budget-sep { color: #94a3b8; margin: 0 0.25rem; }
.budget-total { color: #64748b; }

.slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin: 0.875rem 0 0.625rem;
}

.slider-label {
  font-size: 0.813rem;
  color: #64748b;
  min-width: 60px;
}

.slider-label-right {
  text-align: right;
}

.budget-slider {
  flex: 1;
  accent-color: #2563eb;
  cursor: pointer;
}

.budget-bar-track {
  height: 6px;
  background: #e2e8f0;
  border-radius: 3px;
  overflow: hidden;
  margin-bottom: 0.625rem;
}

.budget-bar-fill {
  height: 100%;
  background: #2563eb;
  transition: width 0.3s ease;
  border-radius: 3px;
}

.budget-bar-fill.over-budget {
  background: #dc2626;
}

.budget-meta {
  font-size: 0.875rem;
  color: #64748b;
}

.budget-warning {
  color: #dc2626;
  font-weight: 600;
}

.card-subtitle {
  font-size: 0.813rem;
  color: #94a3b8;
}

.restocking-table {
  table-layout: fixed;
  width: 100%;
}

.col-select { width: 40px; }
.col-sku { width: 100px; }
.col-name { width: 220px; }
.col-gap { width: 110px; }
.col-cost { width: 100px; }
.col-qty { width: 100px; }
.col-total { width: 120px; }
.col-status { width: 130px; }

.gap-badge {
  display: inline-block;
  background: #ede9fe;
  color: #5b21b6;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 700;
}

.qty-input {
  width: 80px;
  padding: 0.25rem 0.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 4px;
  font-size: 0.875rem;
  color: #0f172a;
}

.qty-input:focus {
  outline: none;
  border-color: #2563eb;
}

.row-selected {
  background: #f0fdf4;
}

.row-excluded {
  opacity: 0.55;
}

.estimated-marker {
  color: #94a3b8;
  font-size: 0.75rem;
  margin-left: 0.25rem;
  cursor: help;
}

.estimated-note {
  font-size: 0.813rem;
  color: #94a3b8;
  padding: 0.5rem 0.75rem 0;
}

.no-recommendations {
  padding: 2rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.order-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0 0;
  border-top: 1px solid #e2e8f0;
  margin-top: 1rem;
}

.order-summary {
  font-size: 0.938rem;
  color: #64748b;
}

.btn-place-order {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.938rem;
  cursor: pointer;
  transition: background 0.2s;
  min-width: 120px;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-place-order:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 10px;
  padding: 1.5rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}

.success-text {
  font-size: 1rem;
  font-weight: 600;
  color: #065f46;
}

.btn-secondary {
  background: white;
  color: #065f46;
  border: 1px solid #6ee7b7;
  padding: 0.5rem 1.25rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s;
  white-space: nowrap;
}

.btn-secondary:hover {
  background: #f0fdf4;
}
</style>
