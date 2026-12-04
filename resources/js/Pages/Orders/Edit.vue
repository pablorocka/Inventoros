<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import OrderItemTabs from '@/Components/Orders/OrderItemTabs.vue';
import SetLines from '@/Components/Orders/SetLines.vue';
import SetPicker from '@/Components/Orders/SetPicker.vue';
import { useOrderSets } from '@/composables/useOrderSets';
import { linesFromOrderItems } from '@/utils/orderSets';
import { Head, Link, useForm } from '@inertiajs/vue3';
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';

const props = defineProps({
    order: Object,
    products: Array,
    sets: { type: Array, default: () => [] },
});

const form = useForm({
    customer_name: props.order.customer_name,
    customer_email: props.order.customer_email,
    customer_address: props.order.customer_address,
    status: props.order.status,
    order_date: props.order.order_date ? props.order.order_date.split('T')[0] : '',
    shipping: props.order.shipping || 0,
    tax: props.order.tax || 0,
    discount_type: props.order.discount_type || null,
    discount_value: parseFloat(props.order.discount_value || 0),
    notes: props.order.notes || '',
    items: props.order.items.filter(item => !item.metadata?.set).map(item => ({
        id: item.id,
        product_id: item.product_id,
        quantity: item.quantity,
        unit_price: parseFloat(item.unit_price),
    })),
    sets: linesFromOrderItems(props.order.items),
});

// Stock already held by this order can be reused while editing it
const heldStock = props.order.items.reduce((held, item) => {
    if (item.product_id) held[item.product_id] = (held[item.product_id] ?? 0) + item.quantity;
    return held;
}, {});

const orderSets = useOrderSets(form, props, heldStock);

const submit = () => {
    if (orderSets.incompleteLines.value) {
        alert('Please select a location for every set in the order.');
        return;
    }

    form.transform(orderSets.withSerializedSets).put(route('orders.update', props.order.id), {
        preserveScroll: true,
    });
};

const getStatusClass = (status) => {
    const classes = {
        pending: 'bg-yellow-900/30 text-yellow-400 border-yellow-800',
        processing: 'bg-blue-900/30 text-blue-400 border-blue-800',
        shipped: 'bg-purple-900/30 text-purple-400 border-purple-800',
        delivered: 'bg-green-900/30 text-green-400 border-green-800',
        cancelled: 'bg-red-900/30 text-red-400 border-red-800',
    };
    return classes[status] || 'bg-gray-900/30 text-gray-400 border-gray-800';
};

const subtotal = computed(() => {
    return form.items.reduce((sum, item) => {
        return sum + (parseFloat(item.quantity || 0) * parseFloat(item.unit_price || 0));
    }, orderSets.setsSubtotal.value);
});

const discountAmount = computed(() => {
    const value = parseFloat(form.discount_value || 0);
    if (!form.discount_type || value <= 0) return 0;
    if (form.discount_type === 'percent') {
        return Math.round(subtotal.value * Math.min(value, 100)) / 100;
    }
    return Math.min(value, subtotal.value);
});

const total = computed(() => {
    return subtotal.value - discountAmount.value + parseFloat(form.tax || 0) + parseFloat(form.shipping || 0);
});

// Product search (same filter as the create-order form)
const searchQuery = ref('');
const showDropdown = ref(false);
const searchBox = ref(null);
const selectedProduct = ref(null);
const quantity = ref(1);

// In-stock products, plus any whose stock this order already holds
const availableProducts = computed(() => {
    return props.products
        .filter(p => p.stock > 0 || heldStock[p.id] > 0)
        .sort((a, b) => a.name.localeCompare(b.name, undefined, { sensitivity: 'base' }));
});

const filteredProducts = computed(() => {
    const query = searchQuery.value.trim().toLowerCase();
    if (!query) return availableProducts.value;

    return availableProducts.value.filter(product =>
        product.name.toLowerCase().includes(query) ||
        product.sku.toLowerCase().includes(query)
    );
});

const selectProduct = (product) => {
    selectedProduct.value = product.id;
    searchQuery.value = `${product.name} (${product.sku})`;
    showDropdown.value = false;
};

const onSearchInput = () => {
    // Typing again discards a previous pick, so Add never adds a product the box no longer shows
    selectedProduct.value = null;
    showDropdown.value = true;
};

const handleClickOutside = (event) => {
    if (searchBox.value && !searchBox.value.contains(event.target)) {
        showDropdown.value = false;
    }
};

onMounted(() => document.addEventListener('click', handleClickOutside));
onBeforeUnmount(() => document.removeEventListener('click', handleClickOutside));

const addItem = () => {
    if (!selectedProduct.value || quantity.value < 1) return;

    const product = props.products.find(p => p.id === selectedProduct.value);
    if (!product) return;

    const existing = form.items.find(item => item.product_id === product.id);
    if (existing) {
        existing.quantity += quantity.value;
    } else {
        form.items.push({
            id: null,
            product_id: product.id,
            quantity: quantity.value,
            unit_price: parseFloat(product.price),
        });
    }

    selectedProduct.value = null;
    searchQuery.value = '';
    quantity.value = 1;
};

// Names for the item rows; order items cover products that are no longer active
const productLabels = computed(() => {
    const labels = {};
    props.order.items.forEach(item => {
        if (item.product_id) labels[item.product_id] = { name: item.product_name, sku: item.sku };
    });
    props.products.forEach(p => { labels[p.id] = { name: p.name, sku: p.sku }; });
    return labels;
});

const removeItem = (index) => {
    form.items.splice(index, 1);
};

const getProductStock = (productId) => {
    const product = props.products.find(p => p.id === productId);
    return product ? product.stock : 0;
};
</script>

<template>
    <Head title="Edit Order" />

    <AuthenticatedLayout>
        <template #header>
            <div class="flex flex-col items-start gap-3 sm:flex-row sm:items-center sm:justify-between">
                <div>
                    <h2 class="font-semibold text-lg sm:text-xl text-gray-900 dark:text-gray-100 leading-tight truncate">
                        Edit Order
                    </h2>
                    <p class="text-sm text-gray-500 dark:text-gray-400 mt-1">
                        Order #{{ order.order_number }}
                    </p>
                </div>
                <Link
                    :href="route('orders.index')"
                    class="inline-flex items-center px-4 py-2 bg-white dark:bg-dark-card border border-gray-200 dark:border-dark-border rounded-md font-semibold text-xs text-gray-600 dark:text-gray-300 uppercase tracking-widest shadow-sm hover:bg-gray-100 dark:hover:bg-dark-bg/50"
                >
                    <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
                    </svg>
                    Back to Orders
                </Link>
            </div>
        </template>

        <div class="py-4 sm:py-12 bg-gray-50 dark:bg-dark-bg min-h-screen">
            <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8">
                <form @submit.prevent="submit">
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <!-- Left Column: Customer Info & Items -->
                        <div class="lg:col-span-2 space-y-6">
                            <!-- Customer Information -->
                            <div class="bg-white dark:bg-dark-card border border-gray-200 dark:border-dark-border shadow-sm sm:rounded-lg p-6">
                                <h3 class="text-lg font-semibold text-gray-900 dark:text-gray-100 mb-4">
                                    Customer Information
                                </h3>

                                <div class="space-y-4">
                                    <div>
                                        <label for="customer_name" class="block text-sm font-medium text-gray-600 dark:text-gray-300">
                                            Customer Name <span class="text-red-500">*</span>
                                        </label>
                                        <input
                                            id="customer_name"
                                            v-model="form.customer_name"
                                            type="text"
                                            class="mt-1 block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 placeholder-gray-500 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                            required
                                        />
                                        <p v-if="form.errors.customer_name" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.customer_name }}
                                        </p>
                                    </div>

                                    <div>
                                        <label for="customer_email" class="block text-sm font-medium text-gray-600 dark:text-gray-300">
                                            Customer Email
                                        </label>
                                        <input
                                            id="customer_email"
                                            v-model="form.customer_email"
                                            type="email"
                                            class="mt-1 block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 placeholder-gray-500 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                        />
                                        <p v-if="form.errors.customer_email" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.customer_email }}
                                        </p>
                                    </div>

                                    <div>
                                        <label for="customer_address" class="block text-sm font-medium text-gray-600 dark:text-gray-300">
                                            Shipping Address
                                        </label>
                                        <textarea
                                            id="customer_address"
                                            v-model="form.customer_address"
                                            rows="3"
                                            class="mt-1 block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 placeholder-gray-500 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                        ></textarea>
                                        <p v-if="form.errors.customer_address" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.customer_address }}
                                        </p>
                                    </div>
                                </div>
                            </div>

                            <!-- Order Items (Editable) -->
                            <div class="bg-white dark:bg-dark-card border border-gray-200 dark:border-dark-border shadow-sm sm:rounded-lg p-6">
                                <h3 class="text-lg font-semibold text-gray-900 dark:text-gray-100 mb-4">
                                    Order Items
                                </h3>

                                <OrderItemTabs>
                                    <template #products>
                                        <!-- Add Item Form -->
                                        <div class="p-4 bg-gray-50 dark:bg-dark-bg border border-gray-200 dark:border-dark-border rounded-lg">
                                            <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
                                                <div class="md:col-span-7">
                                                    <label for="product-search" class="block text-sm font-medium text-gray-600 dark:text-gray-300 mb-1">
                                                        Select Product
                                                    </label>
                                                    <div ref="searchBox" class="relative">
                                                        <input
                                                            id="product-search"
                                                            type="text"
                                                            v-model="searchQuery"
                                                            @focus="showDropdown = true"
                                                            @input="onSearchInput"
                                                            @keydown.esc="showDropdown = false"
                                                            @keydown.enter.prevent="filteredProducts.length === 1 && selectProduct(filteredProducts[0])"
                                                            placeholder="Search product by name or SKU..."
                                                            autocomplete="off"
                                                            class="block w-full rounded-md bg-white dark:bg-dark-card border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                                        />

                                                        <div
                                                            v-if="showDropdown"
                                                            class="absolute z-50 mt-1 w-full max-h-60 overflow-y-auto bg-white dark:bg-dark-card border border-gray-200 dark:border-dark-border rounded-md shadow-lg"
                                                        >
                                                            <div
                                                                v-for="product in filteredProducts"
                                                                :key="product.id"
                                                                @click="selectProduct(product)"
                                                                class="px-3 py-2 cursor-pointer hover:bg-gray-100 dark:hover:bg-dark-bg transition"
                                                            >
                                                                <div class="text-sm font-medium text-gray-900 dark:text-gray-100">
                                                                    {{ product.name }}
                                                                </div>
                                                                <div class="text-xs text-gray-500 dark:text-gray-400">
                                                                    SKU: {{ product.sku }} | Stock: {{ product.stock }}<template v-if="heldStock[product.id]"> (+{{ heldStock[product.id] }} in this order)</template> | ${{ product.price }}
                                                                </div>
                                                            </div>
                                                            <p v-if="!filteredProducts.length" class="px-3 py-4 text-center text-sm text-gray-500 dark:text-gray-400">
                                                                No products found
                                                            </p>
                                                        </div>
                                                    </div>
                                                </div>

                                                <div class="md:col-span-3">
                                                    <label for="add-quantity" class="block text-sm font-medium text-gray-600 dark:text-gray-300 mb-1">
                                                        Quantity
                                                    </label>
                                                    <input
                                                        id="add-quantity"
                                                        v-model.number="quantity"
                                                        type="number"
                                                        min="1"
                                                        class="block w-full rounded-md bg-white dark:bg-dark-card border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                                    />
                                                </div>

                                                <div class="md:col-span-2 flex items-end">
                                                    <button
                                                        type="button"
                                                        @click="addItem"
                                                        :disabled="!selectedProduct"
                                                        class="w-full min-h-[44px] px-4 py-2 bg-primary-400 text-white rounded-md hover:bg-primary-500 transition disabled:opacity-50 disabled:cursor-not-allowed"
                                                    >
                                                        Add
                                                    </button>
                                                </div>
                                            </div>
                                        </div>
                                    </template>
                                    <template #sets>
                                        <SetPicker
                                            :sets="sets"
                                            :available="orderSets.available"
                                            :capacity="orderSets.capacity"
                                            @add="orderSets.addSet"
                                        />
                                    </template>
                                </OrderItemTabs>

                                <SetLines
                                    class="mb-4"
                                    :lines="form.sets"
                                    :state="orderSets.lineState"
                                    :errors="form.errors"
                                    @remove="orderSets.removeLine"
                                    @update-quantity="orderSets.setLineQuantity"
                                />

                                <div v-if="form.errors.items" class="mb-4 p-4 bg-red-900/20 border border-red-800/30 rounded-lg">
                                    <p class="text-sm text-red-300">{{ form.errors.items }}</p>
                                </div>

                                <div v-if="form.items.length === 0 && form.sets.length === 0" class="text-center py-12">
                                    <svg class="w-16 h-16 text-gray-400 mx-auto mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0h-2.586a1 1 0 00-.707.293l-2.414 2.414a1 1 0 01-.707.293h-3.172a1 1 0 01-.707-.293l-2.414-2.414A1 1 0 006.586 13H4" />
                                    </svg>
                                    <p class="text-gray-500 dark:text-gray-400">No items in this order. Search for a product above to add one.</p>
                                </div>

                                <div v-else-if="form.items.length" class="space-y-4">
                                    <div
                                        v-for="(item, index) in form.items"
                                        :key="index"
                                        class="p-4 bg-gray-50 dark:bg-dark-bg border border-gray-200 dark:border-dark-border rounded-lg"
                                    >
                                        <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                                            <!-- Product Selection -->
                                            <div class="md:col-span-5">
                                                <label class="block text-sm font-medium text-gray-600 dark:text-gray-300 mb-1">
                                                    Product
                                                </label>
                                                <div :id="`product-${index}`" class="text-sm">
                                                    <p class="font-medium text-gray-900 dark:text-gray-100 break-words">
                                                        {{ productLabels[item.product_id]?.name ?? 'Unknown product' }}
                                                    </p>
                                                    <p class="text-xs text-gray-500 dark:text-gray-400">
                                                        SKU: {{ productLabels[item.product_id]?.sku ?? '-' }}
                                                    </p>
                                                </div>
                                                <p v-if="form.errors[`items.${index}.product_id`]" class="mt-1 text-xs text-red-400">
                                                    {{ form.errors[`items.${index}.product_id`] }}
                                                </p>
                                            </div>

                                            <!-- Quantity -->
                                            <div class="md:col-span-2">
                                                <label :for="`quantity-${index}`" class="block text-sm font-medium text-gray-600 dark:text-gray-300 mb-1">
                                                    Qty <span class="text-red-500">*</span>
                                                </label>
                                                <input
                                                    :id="`quantity-${index}`"
                                                    v-model.number="item.quantity"
                                                    type="number"
                                                    min="1"
                                                    step="1"
                                                    class="block w-full rounded-md bg-white dark:bg-dark-card border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400 text-sm"
                                                    required
                                                />
                                                <p v-if="form.errors[`items.${index}.quantity`]" class="mt-1 text-xs text-red-400">
                                                    {{ form.errors[`items.${index}.quantity`] }}
                                                </p>
                                            </div>

                                            <!-- Unit Price -->
                                            <div class="md:col-span-2">
                                                <label :for="`price-${index}`" class="block text-sm font-medium text-gray-600 dark:text-gray-300 mb-1">
                                                    Unit Price <span class="text-red-500">*</span>
                                                </label>
                                                <input
                                                    :id="`price-${index}`"
                                                    v-model.number="item.unit_price"
                                                    type="number"
                                                    min="0"
                                                    step="0.01"
                                                    class="block w-full rounded-md bg-white dark:bg-dark-card border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400 text-sm"
                                                    required
                                                />
                                                <p v-if="form.errors[`items.${index}.unit_price`]" class="mt-1 text-xs text-red-400">
                                                    {{ form.errors[`items.${index}.unit_price`] }}
                                                </p>
                                            </div>

                                            <!-- Subtotal -->
                                            <div class="md:col-span-2">
                                                <label class="block text-sm font-medium text-gray-600 dark:text-gray-300 mb-1">
                                                    Subtotal
                                                </label>
                                                <div class="flex items-center h-[38px] px-3 bg-gray-100 dark:bg-dark-bg/50 border border-gray-200 dark:border-dark-border rounded-md">
                                                    <span class="text-sm font-semibold text-gray-900 dark:text-gray-100">
                                                        ${{ ((item.quantity || 0) * (item.unit_price || 0)).toFixed(2) }}
                                                    </span>
                                                </div>
                                            </div>

                                            <!-- Remove Button -->
                                            <div class="md:col-span-1 flex items-end">
                                                <button
                                                    type="button"
                                                    @click="removeItem(index)"
                                                    class="w-full px-3 py-2 bg-red-900/30 hover:bg-red-900/50 text-red-400 border border-red-800/30 rounded-md transition text-sm"
                                                    title="Remove item"
                                                >
                                                    <svg class="w-4 h-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                                                    </svg>
                                                </button>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Right Column: Order Details & Summary -->
                        <div class="space-y-6">
                            <!-- Order Details -->
                            <div class="bg-white dark:bg-dark-card border border-gray-200 dark:border-dark-border shadow-sm sm:rounded-lg p-6">
                                <h3 class="text-lg font-semibold text-gray-900 dark:text-gray-100 mb-4">
                                    Order Details
                                </h3>

                                <div class="space-y-4">
                                    <div>
                                        <label for="order_date" class="block text-sm font-medium text-gray-600 dark:text-gray-300">
                                            Order Date <span class="text-red-500">*</span>
                                        </label>
                                        <input
                                            id="order_date"
                                            v-model="form.order_date"
                                            type="date"
                                            class="mt-1 block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                            required
                                        />
                                        <p v-if="form.errors.order_date" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.order_date }}
                                        </p>
                                    </div>

                                    <div>
                                        <label for="status" class="block text-sm font-medium text-gray-600 dark:text-gray-300">
                                            Status <span class="text-red-500">*</span>
                                        </label>
                                        <select
                                            id="status"
                                            v-model="form.status"
                                            class="mt-1 block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                            required
                                        >
                                            <option value="pending">Pending</option>
                                            <option value="processing">Processing</option>
                                            <option value="shipped">Shipped</option>
                                            <option value="delivered">Delivered</option>
                                            <option value="cancelled">Cancelled</option>
                                        </select>
                                        <p v-if="form.errors.status" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.status }}
                                        </p>
                                    </div>

                                    <div v-if="order.shipped_at" class="text-sm">
                                        <p class="text-gray-500 dark:text-gray-400">Shipped at:</p>
                                        <p class="text-gray-900 dark:text-gray-100 font-medium">
                                            {{ new Date(order.shipped_at).toLocaleString() }}
                                        </p>
                                    </div>

                                    <div v-if="order.delivered_at" class="text-sm">
                                        <p class="text-gray-500 dark:text-gray-400">Delivered at:</p>
                                        <p class="text-gray-900 dark:text-gray-100 font-medium">
                                            {{ new Date(order.delivered_at).toLocaleString() }}
                                        </p>
                                    </div>

                                    <div>
                                        <label for="notes" class="block text-sm font-medium text-gray-600 dark:text-gray-300">
                                            Notes
                                        </label>
                                        <textarea
                                            id="notes"
                                            v-model="form.notes"
                                            rows="3"
                                            class="mt-1 block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 placeholder-gray-500 shadow-sm focus:border-primary-400 focus:ring-primary-400"
                                            placeholder="Internal notes..."
                                        ></textarea>
                                        <p v-if="form.errors.notes" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.notes }}
                                        </p>
                                    </div>
                                </div>
                            </div>

                            <!-- Order Summary -->
                            <div class="bg-white dark:bg-dark-card border border-gray-200 dark:border-dark-border shadow-sm sm:rounded-lg p-6">
                                <h3 class="text-lg font-semibold text-gray-900 dark:text-gray-100 mb-4">
                                    Order Summary
                                </h3>

                                <div class="space-y-3">
                                    <div class="flex justify-between text-sm">
                                        <span class="text-gray-600 dark:text-gray-300">Subtotal</span>
                                        <span class="font-medium text-gray-900 dark:text-gray-100">${{ subtotal.toFixed(2) }}</span>
                                    </div>

                                    <div>
                                        <div class="flex justify-between items-center text-sm mb-1">
                                            <label for="discount_value" class="text-gray-600 dark:text-gray-300">Discount</label>
                                        </div>
                                        <div class="flex gap-2">
                                            <select
                                                id="discount_type"
                                                v-model="form.discount_type"
                                                class="rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400 text-sm"
                                            >
                                                <option :value="null">None</option>
                                                <option value="percent">%</option>
                                                <option value="fixed">$</option>
                                            </select>
                                            <input
                                                id="discount_value"
                                                v-model.number="form.discount_value"
                                                type="number"
                                                step="0.01"
                                                min="0"
                                                :max="form.discount_type === 'percent' ? 100 : undefined"
                                                :disabled="!form.discount_type"
                                                class="block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400 text-sm disabled:opacity-50"
                                            />
                                        </div>
                                        <p v-if="discountAmount > 0" class="mt-1 text-sm text-red-500 dark:text-red-400">
                                            -${{ discountAmount.toFixed(2) }}
                                        </p>
                                        <p v-if="form.errors.discount_value" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.discount_value }}
                                        </p>
                                        <p v-if="form.errors.discount_type" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.discount_type }}
                                        </p>
                                    </div>

                                    <div>
                                        <div class="flex justify-between items-center text-sm mb-1">
                                            <label for="tax" class="text-gray-600 dark:text-gray-300">Tax</label>
                                        </div>
                                        <input
                                            id="tax"
                                            v-model.number="form.tax"
                                            type="number"
                                            step="0.01"
                                            min="0"
                                            class="block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400 text-sm"
                                        />
                                        <p v-if="form.errors.tax" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.tax }}
                                        </p>
                                    </div>

                                    <div>
                                        <div class="flex justify-between items-center text-sm mb-1">
                                            <label for="shipping" class="text-gray-600 dark:text-gray-300">Shipping</label>
                                        </div>
                                        <input
                                            id="shipping"
                                            v-model.number="form.shipping"
                                            type="number"
                                            step="0.01"
                                            min="0"
                                            class="block w-full rounded-md bg-gray-50 dark:bg-dark-bg border-gray-200 dark:border-dark-border text-gray-900 dark:text-gray-100 shadow-sm focus:border-primary-400 focus:ring-primary-400 text-sm"
                                        />
                                        <p v-if="form.errors.shipping" class="mt-1 text-sm text-red-400">
                                            {{ form.errors.shipping }}
                                        </p>
                                    </div>

                                    <div class="pt-3 border-t border-gray-200 dark:border-dark-border">
                                        <div class="flex justify-between items-center">
                                            <span class="text-lg font-semibold text-gray-900 dark:text-gray-100">Total</span>
                                            <span class="text-xl font-bold text-primary-400">${{ total.toFixed(2) }}</span>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- Form Actions -->
                            <div class="bg-white dark:bg-dark-card border border-gray-200 dark:border-dark-border shadow-sm sm:rounded-lg p-6">
                                <div class="flex flex-col gap-3">
                                    <button
                                        type="submit"
                                        class="w-full px-4 py-3 bg-primary-400 text-white rounded-lg font-semibold hover:bg-primary-500 focus:outline-none focus:ring-2 focus:ring-primary-400 focus:ring-offset-2 focus:ring-offset-dark-bg transition"
                                        :class="{ 'opacity-25': form.processing }"
                                        :disabled="form.processing"
                                    >
                                        <span v-if="form.processing">Updating Order...</span>
                                        <span v-else>Update Order</span>
                                    </button>

                                    <Link
                                        :href="route('orders.show', order.id)"
                                        class="w-full px-4 py-3 bg-gray-100 dark:bg-dark-bg text-gray-700 dark:text-gray-300 rounded-lg font-semibold text-center hover:bg-gray-200 dark:hover:bg-dark-bg/80 border border-gray-200 dark:border-dark-border transition"
                                    >
                                        View Order Details
                                    </Link>

                                    <Link
                                        :href="route('orders.index')"
                                        class="w-full px-4 py-3 bg-gray-100 dark:bg-dark-bg text-gray-700 dark:text-gray-300 rounded-lg font-semibold text-center hover:bg-gray-200 dark:hover:bg-dark-bg/80 border border-gray-200 dark:border-dark-border transition"
                                    >
                                        Cancel
                                    </Link>
                                </div>
                            </div>
                        </div>
                    </div>
                </form>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
