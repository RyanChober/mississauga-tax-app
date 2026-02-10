<template>
<div class="tax-form">
    <h2>Tax adjustment application</h2>
    <p>To request a reduction, cancellation, or refund of your property taxes, complete this online application.</p>

    <!-- Property verification section -->
    <div class="card">
        <div class="card-header">
            <span class="number">1</span> Property verification
        </div>
        <div class="card-body">
            <!-- Search By options -->
            <div class="search-options">
                <label>
                    <input type="radio" name="searchBy" value="address" v-model="searchBy" />
                    Property address
                </label>
                <label>
                    <input type="radio" name="searchBy" value="rollNumber" v-model="searchBy" />
                    Roll number
                </label>
            </div>

            <!-- Conditional input fields based on selection -->
            <div v-if="searchBy === 'address'">
                <div class="input-container">
                    <input type="text" v-model="streetNumber" placeholder="Street number" class="input-field" :class="{'input-error': streetNumberError, 'input-valid': !streetNumberError && streetNumber}" @blur="validateStreetNumber" @input="debouncedValidateStreetNumber" aria-describedby="streetNumberError" />
                    <span v-if="!streetNumberError && streetNumber" class="valid-icon">✔</span>
                    <span v-if="!streetNumberError && streetNumber" class="valid-text">Valid Street Number</span>
                </div>
                <input type="text" v-model="unitNumber" placeholder="Unit number (optional)" class="input-field" />
                <div class="input-container">
                    <input type="text" v-model="streetName" placeholder="Street name" class="input-field" :class="{'input-error': streetNameError, 'input-valid': !streetNameError && streetName}" @blur="validateStreetName" @input="throttledValidateStreetName" aria-describedby="streetNameError" />
                    <span v-if="!streetNameError && streetName" class="valid-icon">✔</span>
                    <span v-if="!streetNameError && streetName" class="valid-text">Valid Street Name</span>
                </div>
                <div v-if="streetNumberError" id="streetNumberError" class="error-message" aria-live="assertive">
                    Invalid street number
                </div>
                <div v-if="streetNameError" id="streetNameError" class="error-message" aria-live="assertive">
                    Invalid street name
                </div>
            </div>

            <div v-if="searchBy === 'rollNumber'">
                <input type="text" v-model="rollNumber" placeholder="Roll number" class="input-field" :class="{'input-error': rollNumberError, 'input-valid': !rollNumberError && rollNumber}" @blur="validateRollNumber" aria-describedby="rollNumberError" />
                <span v-if="!rollNumberError && rollNumber" class="valid-icon">✔</span>
                <span v-if="!rollNumberError && rollNumber" class="valid-text">Valid Roll Number</span>
                <div v-if="rollNumberError" id="rollNumberError" class="error-message" aria-live="assertive">
                    Invalid roll number
                </div>
            </div>

            <!-- Terms of service checkbox -->
            <div class="terms-of-service">
                <label>
                    <input type="checkbox" v-model="agreeToTerms" />
                    I agree to the terms of service
                </label>
            </div>
        </div>
    </div>

    <!-- Next Button Section -->
    <div class="next-button">
        <button class="submit-btn" :disabled="!isNextButtonEnabled" @click="goToTaxationYear">
            Next
        </button>
    </div>

    <!-- Taxation Year Section (heading is now handled inside TaxationYear component) -->
    <div v-show="showTaxationYear">
        <TaxationYear />
        <SubmitForm />
    </div>
</div>
</template>

<script>
// Import debounce and throttle from lodash
import debounce from 'lodash/debounce';
import throttle from 'lodash/throttle';
import TaxationYear from './TaxationYear.vue';
import SubmitForm from './SubmitForm.vue';

export default {
    name: 'TaxForm',
    components: {
        TaxationYear,
        SubmitForm,
    },
    data() {
        return {
            searchBy: 'address', // Default to property address
            streetNumber: '',
            unitNumber: '',
            streetName: '',
            rollNumber: '',
            agreeToTerms: false,
            streetNumberError: false,
            streetNameError: false,
            rollNumberError: false,
            showTaxationYear: false, // Track visibility of TaxationYear content
        };
    },
    computed: {
        // Compute if the Next button should be enabled
        isNextButtonEnabled() {
            const isStreetValid = !this.streetNumberError && this.streetNumber && !this.streetNameError && this.streetName;
            const isRollNumberValid = !this.rollNumberError && this.rollNumber;
            return this.agreeToTerms && (isStreetValid || isRollNumberValid);
        },
    },
    methods: {
        // Debounced function to validate street number
        debouncedValidateStreetNumber: debounce(function () {
            this.validateStreetNumber();
        }, 2000), // 2000ms delay after the user stops typing

        // Throttled function to validate street name
        throttledValidateStreetName: throttle(function () {
            this.validateStreetName();
        }, 2000), // 2000ms interval between function executions
        // Validate street number separately
        validateStreetNumber() {
            const validStreetNumbers = ['123', '456', '789', '101', '202'];
            this.streetNumberError = !validStreetNumbers.includes(this.streetNumber);
        },

        // Validate street name separately
        validateStreetName() {
            const validStreetNames = [
                'Main Street', 'Elm Avenue', 'Oak Drive', 'Maple Road', 'Pine Lane'
            ];
            const fullAddress = `${this.streetNumber} ${this.streetName}`;
            this.streetNameError = !validStreetNames.some((name) => fullAddress.includes(name));
            
        },
        // Validate roll number
        validateRollNumber() {
            const validRollNumbers = ['123', '1234', '12345', '123456', '1234567'];
            this.rollNumberError = !validRollNumbers.includes(this.rollNumber);
        },

        // Show the Taxation Year section when Next button is clicked
        goToTaxationYear() {
            this.showTaxationYear = true;
        },
    },
};
</script>

<style scoped>
.tax-form {
    width: 100%;
    max-width: 800px;
    margin: 20px auto;
    font-family: Arial, sans-serif;
    padding: 10px;
}

h2 {
    text-align: left;
    margin-bottom: 20px;
}

.card {
    border: 1px solid #ccc;
    border-radius: 8px;
    margin-top: 20px;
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

.input-field {
    margin-bottom: 15px;
    padding: 10px;
    font-size: 1rem;
    border: 1px solid #ccc;
    border-radius: 4px;
}

.input-error {
    border-color: red;
}

.input-valid {
    border-color: green;
}

.valid-text {
    color: green;
}

.valid-icon {
    color: green;
    font-size: 1.2rem;
    position: absolute;
    right: 10px;
    top: 20px;
}

.error-message {
    color: red;
    font-size: 0.9rem;
}

.search-options {
    margin-bottom: 20px;
}

.search-options label {
    margin-right: 15px;
}

.terms-of-service {
    margin-top: 10px;
}

.next-button {
    margin-top: 20px;
}

.submit-btn {
    background-color: #0077c8;
    color: white;
    padding: 10px;
    border: none;
    font-size: 1rem;
    cursor: pointer;
}

.submit-btn:hover {
    background-color: #005bb5;
}

.submit-btn:disabled {
    background-color: #ccc;
    cursor: not-allowed;
}

/* Responsive Design */
@media (max-width: 768px) {
    .tax-form {
        width: 90%;
        padding: 15px;
    }

    .input-field {
        width: 100%;
        margin-bottom: 10px;
    }
}

@media (max-width: 600px) {
    .tax-form {
        width: 100%;
        padding: 10px;
    }

    .card-header {
        font-size: 1rem;
    }

    .input-field {
        padding: 8px;
        font-size: 0.9rem;
    }
}
</style>