# Vue Component Analysis — `client/src/views/` (+ composables/, components/)

## Summary

Scanned all 8 view files (4,173 lines total: Backlog, Dashboard, Demand, Inventory, Orders, Reports, Restocking, Spending), the 3 composables (`useFilters`, `useAuth`, `useI18n`), and the shared `components/` + `utils/currency.js`. The project consistently uses `export default { setup() {...} }` Composition API with `ref`/`computed`/`watch`, matching the pattern documented in the project's own `client/CLAUDE.md` — **except `Reports.vue`, which is written entirely in Options API** (`data()`/`methods`/`mounted()`) and bypasses almost every shared convention in the codebase. That's the single biggest finding. The other two notable issues are a copy-pasted "filter list by matching inventory SKUs" business rule appearing identically in three files, and a currency-symbol/category-translation pattern re-implemented per-view instead of reusing `useI18n`/`utils/currency.js`.

## Performance

### `topProducts` computed does an O(orders × items) inventory lookup instead of O(1)
- **Where:** `client/src/views/Dashboard.vue:489-546`
- **Issue:** Inside the `allOrders.value.forEach(order => order.items.forEach(item => ...))` double loop, each iteration calls `inventoryItems.value.find(i => i.sku === sku)` — a linear scan of the full inventory array for every single order line item.
- **Why it matters:** This computed re-runs whenever `allOrders`/`inventoryItems`/filters change (i.e., on every filter interaction), and its cost scales with `orders × items × inventorySize`. With larger mock datasets this is the one place in the dashboard that could visibly lag.
- **Suggested fix:** Build a `Map` from `inventoryItems.value` keyed by `sku` once at the top of the computed (`const invBySku = new Map(inventoryItems.value.map(i => [i.sku, i]))`), then use `invBySku.get(sku)` inside the loop.

### `formatDate` re-invokes `useI18n()` on every call instead of reusing the composable instance
- **Where:** `client/src/views/Dashboard.vue:635-641`, `client/src/views/Orders.vue:200-208`
- **Issue:** `const { currentLocale } = useI18n()` is called *inside* the `formatDate` function body, even though `useI18n()` is already called once at the top of `setup()`. Because `useFilters`/`useI18n`-style composables here use module-level singleton refs, this doesn't create new state, but it's an unnecessary extra function call (and object/computed allocation inside `useI18n()`) on every single date render in a table.
- **Why it matters:** Minor per-call cost, but it runs once per row per render in tables with many dates — needless churn, and it's a pattern that could become genuinely expensive if `useI18n()` is ever changed to do real setup work.
- **Suggested fix:** Destructure `currentLocale` alongside `t`/`currentCurrency` once at the top of `setup()` and reference it directly in `formatDate`.

### `getCircleSegment(...)` is called repeatedly in the template with overlapping work
- **Where:** `client/src/views/Dashboard.vue:90-102`
- **Issue:** Four `stroke-dashoffset` bindings each call `getCircleSegment(...)` one-to-three times, recomputing `(value / totalOrders.value) * 440` redundantly on every render (the offsets are literally sums of earlier segment values).
- **Why it matters:** Low cost today (it's cheap arithmetic on 4 values), but it's exactly the "method call in template that reruns every render" pattern — and the donut segment math duplicates itself inline rather than being derived once.
- **Suggested fix:** Optional — move the four segment/offset values into a single `donutSegments` computed that returns `{ delivered: {dash, offset}, shipped: {...}, ... }` once per data change. Low priority given the small, fixed (4-item) input.

### `Reports.vue` reimplements `.toLocaleString()` by hand with manual char loops
- **Where:** `client/src/views/Reports.vue:214-240` (`formatNumber`)
- **Issue:** `formatNumber` manually walks the string backwards to insert comma separators, instead of using `Number.prototype.toLocaleString()` the way every other view in the project does (e.g. `Orders.vue:72`, `Inventory.vue:64`).
- **Why it matters:** Slower, harder to read, and locale-unaware (hardcoded comma/period, won't adapt for the app's existing Japanese locale support the way `useI18n`'s `currentCurrency` does elsewhere).
- **Suggested fix:** Replace with `value.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })`.

## Code Reuse

### Duplicated "filter list by matching inventory SKUs" business rule
- **Where:** `client/src/views/Backlog.vue:101-109`, `client/src/views/Demand.vue:132-140`, `client/src/views/Dashboard.vue:551-559`
- **Pattern:** All three files contain the *same* computed, nearly verbatim:
  ```js
  if (selectedLocation.value === 'all' && selectedCategory.value === 'all') {
    return allX.value
  }
  const validSkus = new Set(inventoryItems.value.map(item => item.sku))
  return allX.value.filter(x => validSkus.has(x.item_sku /* or f.item_sku */))
  ```
  This is a real business rule (how warehouse/category filters cascade onto backlog and demand data that the API itself doesn't filter), copy-pasted three times — the kind of duplication that's a correctness risk, not just a style one, since a future tweak to the rule (e.g., changing `'all'`/`'all'` short-circuit logic) could easily be made in two files and missed in the third.
- **Suggested extraction:** A composable, e.g. `composables/useSkuFilteredList.js`:
  ```js
  export function useSkuFilteredList(allItemsRef, inventoryItemsRef, skuField, { selectedLocation, selectedCategory }) {
    return computed(() => {
      if (selectedLocation.value === 'all' && selectedCategory.value === 'all') {
        return allItemsRef.value
      }
      const validSkus = new Set(inventoryItemsRef.value.map(i => i.sku))
      return allItemsRef.value.filter(item => validSkus.has(item[skuField]))
    })
  }
  ```
  Each of the three call sites becomes a one-line call instead of a 9-line reimplementation.

### Currency symbol (`¥`/`$`) re-derived in four views instead of using the existing `utils/currency.js`
- **Where:** `client/src/views/Orders.vue:142-144`, `client/src/views/Inventory.vue:101-103`, `client/src/views/Restocking.vue:127-129, 143-148`, `client/src/views/Spending.vue:382-384`
- **Pattern:** Each file has its own `const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')`, even though the project already has `utils/currency.js` with `formatCurrency`/`formatCurrencyWithDecimals` that encode this same USD/JPY branching (and `Dashboard.vue` and `Spending.vue` already import `formatCurrency` from there). `Restocking.vue` goes further and reimplements full currency formatting inline (`formatCurrency` local function, lines 143-148) using `toLocaleString('en-US', { style: 'currency', ... })` — a third distinct implementation of "format this number as the current currency" living alongside `utils/currency.js`'s two existing ones.
- **Why it matters:** Three different currency-formatting code paths across the app (the shared util, the per-view `currencySymbol` + manual string concatenation, and Restocking's `toLocaleString` with `style: 'currency'`) means visual/rounding inconsistencies are only one edit away — e.g. `formatCurrency` in `utils/currency.js` rounds JPY with `Math.round`, but Restocking's local version lets `toLocaleString` do its own currency rounding, which can disagree on edge values.
- **Suggested extraction:** Add `currencySymbol` as an export of `useI18n()` itself (it already owns `currentCurrency`), e.g. `currencySymbol: computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')`, and have every view consume `formatCurrency`/`currencySymbol` from there instead of re-deriving. Retire Restocking's local `formatCurrency`.

### `translateCategory` with the same 5-category map duplicated in three views
- **Where:** `client/src/views/Inventory.vue:188-197`, `client/src/views/Dashboard.vue:604-613`, and a near-duplicate inside `client/src/views/Spending.vue:429-448` (`translateCategory`, which also folds in a second "spending categories" map)
- **Pattern:** The literal object `{ 'Circuit Boards': t('categories.circuitBoards'), 'Sensors': ..., 'Actuators': ..., 'Controllers': ..., 'Power Supplies': ... }` is retyped in each file.
- **Why it matters:** `useI18n()` already centralizes the analogous `translateProductName`/`translateCustomerName`/`translateWarehouse` helpers — category translation is the obvious missing sibling, and right now a new category added to the data model requires editing this map in three places instead of one.
- **Suggested extraction:** Move `translateCategory` into `composables/useI18n.js` next to `translateWarehouse`, following the exact pattern already established there. Spending's extra "spending categories" map (`Raw Materials`, `Components`, etc.) can stay local to Spending or become a second exported helper (`translateSpendingCategory`) in the same composable.

### Identical fetch/loading/error scaffold repeated across every view
- **Where:** `Backlog.vue`, `Demand.vue`, `Orders.vue`, `Inventory.vue`, `Restocking.vue`, `Spending.vue`, `Dashboard.vue` — all follow:
  ```js
  const loading = ref(true)
  const error = ref(null)
  const loadX = async () => {
    try {
      loading.value = true
      ...
      x.value = await api.getX(...)
    } catch (err) {
      error.value = 'Failed to load X: ' + err.message
    } finally {
      loading.value = false
    }
  }
  watch([...filterRefs], () => loadX())
  onMounted(loadX)
  ```
- **Pattern:** This is already documented as *the* standard pattern in `client/CLAUDE.md`, which is good — it's consistent — but it's consistent because it's pasted seven times, not shared. Each file also re-derives its own subset of `[selectedPeriod, selectedLocation, selectedCategory, selectedStatus]` to watch.
- **Suggested extraction:** A `useAsyncResource` (or `useFilteredLoader`) composable that takes a loader function and the filter refs it should react to, and returns `{ loading, error, data, reload }`:
  ```js
  // composables/useAsyncResource.js
  export function useAsyncResource(loaderFn, watchRefs = []) {
    const loading = ref(true)
    const error = ref(null)
    const data = ref(null)
    const reload = async () => {
      try {
        loading.value = true
        error.value = null
        data.value = await loaderFn()
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }
    if (watchRefs.length) watch(watchRefs, reload)
    onMounted(reload)
    return { loading, error, data, reload }
  }
  ```
  This is the highest-leverage single extraction available (7 call sites), though it's also the most invasive to retrofit since each view's error message and loader shape differ slightly — treat as a larger, deliberate refactor rather than a quick patch.

### `Reports.vue` is written in a different paradigm than the rest of the app
- **Where:** `client/src/views/Reports.vue` (entire file)
- **Pattern:** Uses Options API (`data()`, `methods`, `mounted()`) instead of the `setup()` Composition API every other view uses; calls `axios` directly with a hardcoded `http://localhost:8001/api/...` URL instead of going through `client/src/api.js`; does not use `useFilters` (so it silently ignores the global Time Period/Warehouse/Category/Status filters that every other page respects); does not use `useI18n` (all text is hardcoded English, breaking the app's Japanese locale support); and leaves ~15 `console.log` debug statements in production code.
- **Why it matters:** This is both a reuse problem and a correctness/consistency risk — Reports' revenue/order totals are computed independently from the same underlying order data `Spending.vue` already aggregates (`totalRevenue`, `totalOrders` in Reports vs. `revenueMetrics` in Spending), via a separate backend endpoint and separate manual reduce loops, so the two views could drift. It's also the one page that won't respond to the filter bar at all, which will look like a bug to users switching warehouses/periods and watching Reports not update.
- **Suggested fix:** Rewrite to match the Composition API shape in `client/CLAUDE.md`'s own template: `setup()` + `ref`/`computed`, import `api` from `../api.js` instead of raw `axios`, wire in `useFilters`/`useI18n`, and remove the console logging. This is a larger task than the other items here (full-file rewrite) — flagging it for prioritization rather than attempting inline.

## Lower-priority / optional

- **`Reports.vue` uses array index as `:key`** (`v-for="(q, index) in quarterlyData" :key="index"`, same for `monthlyData`) — technically against the project's own stated convention, but these lists are never reordered/spliced/filtered client-side, so it's cosmetic rather than a real reactivity bug. Worth fixing opportunistically if/when Reports.vue is otherwise touched.
- **Three views independently fetch `api.getInventory()` with the same filters** (`Backlog.vue`, `Demand.vue`, `Dashboard.vue` all call it to cross-reference SKUs) rather than sharing one fetch. This is more of an API/data-layer concern than a Vue component-structure one, but it's adjacent to the SKU-filter duplication above and would naturally fall out of extracting a shared composable that owns both the inventory fetch and the SKU-filtering logic.
- **`v-memo`/`v-once` candidates:** none of the large tables (Orders, Dashboard's top-products/backlog tables) have genuinely static rows, so there's no clear `v-memo` win here — not flagging further.

---

No files were edited — this is a report-only pass. Recommend doing the `useSkuFilteredList` extraction (removes a real correctness risk, small blast radius) and moving `currencySymbol`/`translateCategory` into `useI18n` (small, mechanical, immediately removes drift risk) first. The `Reports.vue` rewrite and the shared `useAsyncResource` composable are bigger jobs worth scoping/discussing separately before implementing.

*Generated by the `vue-optimizer` Claude Code skill.*
