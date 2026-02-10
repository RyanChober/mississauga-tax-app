<template>
<div class="card">
    <div class="card-header">
        <span class="number">2</span> Taxation Year
    </div>
    <div class="card-body">
        <label for="taxationYear">Taxation Year</label>
        <select v-model="selectedYear" id="taxationYear">
            <option value="" disabled selected>Select Year</option>
            <option v-for="year in availableYears" :key="year" :value="year">
                {{ year }}
            </option>
        </select>

        <!-- Display selected year -->
        <div v-if="selectedYear" class="selected-year">
            <p>You have selected: <strong>{{ selectedYear }}</strong></p>
        </div>

        <!-- Error message if no year is selected -->
        <div v-if="!selectedYear" class="error-message">
            <p>Please select a taxation year.</p>
        </div>
    </div>
</div>
</template>

<script>
export default {
    name: "TaxationYear",
    data() {
        return {
            // List of available years; these can be fetched dynamically or hardcoded
            availableYears: [2021, 2022, 2023, 2024],
            selectedYear: null, // Store the selected year
        };
    },
    methods: {
        // You can add methods for additional logic if needed
    },
};
</script>

<style scoped>
.card {
    border: 1px solid #ccc;
    border-radius: 8px;
    margin-top: 20px;
    width: 100%;
    /* Ensure it takes up full width of its container */
    max-width: 800px;
    /* Same as the TaxForm width */
    align-items: center;
}

.card-header {
    background-color: #0077c8;
    color: white;
    padding: 10px;
    font-size: 1.2rem;
    display: flex;
    justify-content: flex-start;
    align-items: center;
}

.card-header .number {
    background-color: #005bb5;
    border-radius: 50%;
    color: white;
    padding: 5px 10px;
    margin-right: 10px;
}

.card-body {
    padding: 15px;
    display: flex;
    flex-direction: column;
}

.selected-year {
    color: green;
}

.error-message {
    color: red;
    font-size: 0.9rem;
}

select {
    margin-bottom: 15px;
    padding: 10px;
    font-size: 1rem;
    border: 1px solid #ccc;
    border-radius: 4px;
    width: 100%;
    /* Ensure select field spans the full width of the container */
}

/* Responsive Design */
@media (max-width: 768px) {
    .card-body {
        padding: 10px;
    }
}

@media (max-width: 600px) {
    .card-header {
        font-size: 1rem;
    }

    select {
        font-size: 0.9rem;
    }
}
</style>
