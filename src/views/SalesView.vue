<template>
    <MainLayout>
        <div class="sales-screen">
            <h2>Sales</h2>

            <p v-if="groupedSales.length === 0">No sales yet.</p>

            <template v-else>
                <Tabs>
                    <Tab v-for="day in groupedSales" :key="day.key" :title="day.label">
                        <div class="sales-day-summary">
                            <h3>Daily totals</h3>
                            <div class="sales-summary-grid">
                                <div>
                                    <span>Units sold</span>
                                    <strong>{{ day.totals.units }}</strong>
                                </div>
                                <div>
                                    <span>Recipes sold</span>
                                    <strong>{{ day.totals.recipes }}</strong>
                                </div>
                                <div>
                                    <span>Total revenue</span>
                                    <strong>{{ formatCurrency(day.totals.revenue) }}</strong>
                                </div>
                            </div>
                        </div>

                        <div v-for="category in day.categories" :key="category.name" class="sales-category">
                            <h3>{{ category.name }}</h3>
                            <table class="sales-table">
                                <thead>
                                    <tr>
                                        <th style="width: 25%;" scope="col">Recipe</th>
                                        <th style="width: 25%;" scope="col">Amount sold</th>
                                        <th style="width: 25%;" scope="col">Price per unit</th>
                                        <th style="width: 25%;" scope="col">Total</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr v-for="recipe in category.recipes" :key="recipe.name">
                                        <td>{{ recipe.name }}</td>
                                        <td>{{ recipe.quantity }}</td>
                                        <td>{{ formatCurrency(recipe.price ?? 0) }}</td>
                                        <td>{{ formatCurrency((recipe.price ?? 0) * recipe.quantity) }}</td>
                                    </tr>
                                    <tr class="sales-total-row">
                                        <td>Total</td>
                                        <td>{{ category.totals.units }}</td>
                                        <td>—</td>
                                        <td>{{ formatCurrency(category.totals.revenue) }}</td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </Tab>
                    <Tab v-if="groupedSales.length > 1" title="All time">
                        <div class="sales-day-summary">
                            <div class="sales-summary-header">
                                <h3>All-time totals</h3>
                                <button
                                    type="button"
                                    class="sales-export-button"
                                    @click="exportAllSales"
                                >
                                    Export CSV
                                </button>
                            </div>
                            <div class="sales-summary-grid">
                                <div>
                                    <span>Units sold</span>
                                    <strong>{{ allTimeSummary.totals.units }}</strong>
                                </div>
                                <div>
                                    <span>Sales</span>
                                    <strong>{{ allTimeSummary.totals.recipes }}</strong>
                                </div>
                                <div>
                                    <span>Total revenue</span>
                                    <strong>{{ formatCurrency(allTimeSummary.totals.revenue) }}</strong>
                                </div>
                            </div>
                            <p class="sales-export-note">
                                Exports one row per sale. Unit prices use current recipe prices; historical prices are not stored.
                            </p>
                        </div>

                        <div
                            v-for="category in allTimeSummary.categories"
                            :key="category.name"
                            class="sales-category"
                        >
                            <h3>{{ category.name }}</h3>
                            <table class="sales-table">
                                <thead>
                                    <tr>
                                        <th style="width: 25%;" scope="col">Recipe</th>
                                        <th style="width: 25%;" scope="col">Amount sold</th>
                                        <th style="width: 25%;" scope="col">Price per unit</th>
                                        <th style="width: 25%;" scope="col">Total</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr v-for="recipe in category.recipes" :key="recipe.name">
                                        <td>{{ recipe.name }}</td>
                                        <td>{{ recipe.quantity }}</td>
                                        <td>{{ formatCurrency(recipe.price ?? 0) }}</td>
                                        <td>{{ formatCurrency((recipe.price ?? 0) * recipe.quantity) }}</td>
                                    </tr>
                                    <tr class="sales-total-row">
                                        <td>Total</td>
                                        <td>{{ category.totals.units }}</td>
                                        <td>—</td>
                                        <td>{{ formatCurrency(category.totals.revenue) }}</td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </Tab>
                </Tabs>
            </template>
        </div>
    </MainLayout>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useToast } from 'vue-toast-notification'
import MainLayout from '../components/layout/MainLayout.vue'
import Tabs from '../components/Tabs.vue'
import Tab from '../components/Tab.vue'
import { db, type Category, type Recipe, type Sale } from '../database/database'

const toast = useToast({ position: 'top-right' })
const sales = ref<Sale[]>([])
const recipes = ref<Recipe[]>([])
const categories = ref<Category[]>([])

const groupedSales = computed(() => {
    const days = new Map<string, {
        key: string
        label: string
        categories: Map<string, {
            id: number
            name: string
            recipes: Map<string, { name: string; quantity: number; price?: number | undefined }>
            totals: { units: number; revenue: number }
        }>
        totals: { units: number; revenue: number; recipes: number }
    }>()

    for (const sale of sales.value) {
        const dayKey = getDayKey(sale.timestamp)
        let day = days.get(dayKey)

        if (!day) {
            day = {
                key: dayKey,
                label: formatDay(sale.timestamp),
                categories: new Map(),
                totals: { units: 0, revenue: 0, recipes: 0 }
            }
            days.set(dayKey, day)
        }

        const recipe = recipes.value.find(item => item.id === sale.recipeId)
        const category = categories.value.find(item => item.id === recipe?.categoryId)
        const categoryId = category?.id ?? Number.MAX_SAFE_INTEGER
        const categoryName = category?.name ?? 'Unknown category'
        let categorySales = day.categories.get(categoryName)

        if (!categorySales) {
            categorySales = {
                id: categoryId,
                name: categoryName,
                recipes: new Map(),
                totals: { units: 0, revenue: 0 }
            }
            day.categories.set(categoryName, categorySales)
        }

        const recipeName = recipe?.name ?? 'Unknown recipe'
        const recipeSales = categorySales.recipes.get(recipeName)
        const unitPrice = recipe?.price ?? 0
        const saleTotal = unitPrice * sale.quantity

        if (recipeSales) {
            recipeSales.quantity += sale.quantity
        } else {
            categorySales.recipes.set(recipeName, {
                name: recipeName,
                quantity: sale.quantity,
                price: recipe?.price
            })
        }

        categorySales.totals.units += sale.quantity
        categorySales.totals.revenue += saleTotal
        day.totals.units += sale.quantity
        day.totals.revenue += saleTotal
        day.totals.recipes += 1
    }

    return [...days.values()]
        .sort((first, second) => second.key.localeCompare(first.key))
        .map(day => ({
            ...day,
            categories: [...day.categories.values()]
                .sort((first, second) => first.id - second.id)
                .map(category => ({
                    ...category,
                    recipes: [...category.recipes.values()].map(recipe => ({
                        ...recipe,
                        total: (recipe.price ?? 0) * recipe.quantity
                    })),
                    totals: {
                        units: category.totals.units,
                        revenue: category.totals.revenue
                    }
                })),
            totals: {
                units: day.totals.units,
                revenue: day.totals.revenue,
                recipes: day.totals.recipes
            }
        }))
})

const allTimeSummary = computed(() => {
    const categoryMap = new Map<string, {
        id: number
        name: string
        recipes: Map<string, { name: string; quantity: number; price?: number | undefined }>
        totals: { units: number; revenue: number }
    }>()
    const totals = { units: 0, revenue: 0, recipes: 0 }

    for (const day of groupedSales.value) {
        totals.units += day.totals.units
        totals.revenue += day.totals.revenue
        totals.recipes += day.totals.recipes

        for (const category of day.categories) {
            let allTimeCategory = categoryMap.get(category.name)
            if (!allTimeCategory) {
                allTimeCategory = {
                    id: category.id,
                    name: category.name,
                    recipes: new Map(),
                    totals: { units: 0, revenue: 0 }
                }
                categoryMap.set(category.name, allTimeCategory)
            }

            allTimeCategory.totals.units += category.totals.units
            allTimeCategory.totals.revenue += category.totals.revenue

            for (const recipe of category.recipes) {
                const allTimeRecipe = allTimeCategory.recipes.get(recipe.name)
                if (allTimeRecipe) {
                    allTimeRecipe.quantity += recipe.quantity
                } else {
                    allTimeCategory.recipes.set(recipe.name, {
                        name: recipe.name,
                        quantity: recipe.quantity,
                        price: recipe.price
                    })
                }
            }
        }
    }

    return {
        totals,
        categories: [...categoryMap.values()]
            .sort((first, second) => first.id - second.id)
            .map(category => ({
                ...category,
                recipes: [...category.recipes.values()],
                totals: category.totals
            }))
    }
})

onMounted(async () => {
    recipes.value = await db.recipes.toArray()
    categories.value = await db.categories.toArray()
    sales.value = await db.sales.toArray()
})

function getDayKey(date: Date) {
    const year = date.getFullYear()
    const month = String(date.getMonth() + 1).padStart(2, '0')
    const day = String(date.getDate()).padStart(2, '0')
    return `${year}-${month}-${day}`
}

function formatDay(date: Date) {
    return date.toLocaleDateString('en-GB', { day: '2-digit', month: '2-digit', year: '2-digit' })
}

function formatCurrency(value: number) {
    return new Intl.NumberFormat('en-GB', {
        style: 'currency',
        currency: 'EUR'
    }).format(value)
}

function exportAllSales() {
    try {
        const recipeById = new Map(recipes.value.map(recipe => [recipe.id, recipe]))
        const categoryById = new Map(categories.value.map(category => [category.id, category]))
        const rows: Array<Array<string | number>> = [[
            'sale_id',
            'sale_group_id',
            'timestamp_utc',
            'category',
            'recipe',
            'quantity',
            'current_unit_price_eur',
            'line_total_eur'
        ]]

        const orderedSales = [...sales.value].sort((first, second) =>
            first.timestamp.getTime() - second.timestamp.getTime()
            || (first.id ?? 0) - (second.id ?? 0)
        )

        for (const sale of orderedSales) {
            const recipe = recipeById.get(sale.recipeId)
            const category = recipe ? categoryById.get(recipe.categoryId) : undefined
            const unitPrice = recipe?.price ?? 0

            rows.push([
                sale.id ?? '',
                sale.saleGroupId ?? '',
                sale.timestamp.toISOString(),
                category?.name ?? 'Unknown category',
                recipe?.name ?? 'Unknown recipe',
                sale.quantity,
                unitPrice,
                unitPrice * sale.quantity
            ])
        }

        const csv = rows
            .map(row => row.map(escapeCsvCell).join(','))
            .join('\r\n')
        const blob = new Blob(['\uFEFF', csv], { type: 'text/csv;charset=utf-8' })
        const url = URL.createObjectURL(blob)
        const link = document.createElement('a')
        link.href = url
        link.download = `bartendr-sales-${new Date().toISOString().slice(0, 10)}.csv`
        link.click()
        window.setTimeout(() => URL.revokeObjectURL(url), 1000)
        toast.success('Sales CSV export started.')
    } catch (error) {
        console.error('Failed to export sales CSV', error)
        toast.error('Failed to export sales CSV.')
    }
}

function escapeCsvCell(value: string | number) {
    let text = String(value)
    if (typeof value === 'string' && /^[\s]*[=+\-@]/.test(value)) {
        text = `'${text}`
    }
    return `"${text.replace(/"/g, '""')}"`
}
</script>

<style>
    .sales-screen {
        width: 100%;
        text-align: left;
        padding: 1rem;
        box-sizing: border-box;
    }

    .sales-category {
        margin-bottom: 2rem;
    }

    .sales-day-summary {
        margin-bottom: 1.5rem;
        border: 1px solid var(--border);
        border-radius: 0.5rem;
        padding: 1rem;
        background: rgba(255, 255, 255, 0.02);
    }

    .sales-day-summary h3 {
        margin: 0 0 0.75rem;
        color: var(--text-h);
    }

    .sales-summary-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 1rem;
        margin-bottom: 0.75rem;
    }

    .sales-summary-header h3 {
        margin: 0;
    }

    .sales-export-button {
        flex: 0 0 auto;
        padding: 0.6rem 0.9rem;
        border: 0;
        border-radius: 0.4rem;
        background: var(--accent);
        color: var(--text-button, white);
        font: inherit;
        font-weight: 600;
        cursor: pointer;
    }

    .sales-export-button:hover,
    .sales-export-button:focus-visible {
        filter: brightness(1.1);
    }

    .sales-export-note {
        margin: 1rem 0 0;
        color: var(--text);
        opacity: 0.75;
        font-size: 0.8rem;
    }

    .sales-summary-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
        gap: 1rem;
    }

    .sales-summary-grid > div {
        display: flex;
        flex-direction: column;
        gap: 0.2rem;
    }

    .sales-summary-grid span {
        color: var(--text);
        opacity: 0.8;
        font-size: 0.8rem;
    }

    .sales-summary-grid strong {
        color: var(--text-h);
        font-size: 1.05rem;
    }

    .sales-category h3 {
        margin: 0 0 0.75rem;
        color: var(--text-h);
    }

    .sales-table {
        width: 100%;
        border-collapse: collapse;
        text-align: left;
    }

    .sales-table th,
    .sales-table td {
        padding: 0.7rem 0.75rem;
        border-bottom: 1px solid var(--border);
    }

    .sales-table th {
        color: var(--text);
        font-size: 0.85rem;
        font-weight: 600;
    }

    .sales-table th:not(:first-child),
    .sales-table td:not(:first-child) {
        text-align: right;
    }

    .sales-total-row td {
        font-weight: 700;
        color: var(--text-h);
        border-top: 2px solid var(--border);
    }

    .empty-value {
        color: var(--text);
        opacity: 0.7;
    }
</style>
