<template>
<div>
    <!-- Submit Form Button -->
    <button @click="submitForm">Submit Form</button>

    <!-- Success Message -->
    <p v-if="formSubmitted">Form has been submitted successfully!</p>
</div>
</template>

<script>
export default {
    name: "SubmitForm",
    data() {
        return {
            formSubmitted: false,
        };
    },
    methods: {
        submitForm() {
            // Simulate form submission
            this.formSubmitted = true;
        },
    },
};
</script>
