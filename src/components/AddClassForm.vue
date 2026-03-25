<script>
export default {
  name: "AddClassForm",
  data() {
    return {
      form: {
        name: "",
        coach: "",
        date: "",
        time: "",
        capacity: "",
      },
      errors: {},
    };
  },
  methods: {
    validateForm() {
      const newErrors = {};

      if (!this.form.name.trim()) {
        newErrors.name = "Class name is required.";
      }

      if (!this.form.coach.trim()) {
        newErrors.coach = "Coach name is required.";
      }

      if (!this.form.date) {
        newErrors.date = "Date is required.";
      }

      if (!this.form.time) {
        newErrors.time = "Time is required.";
      }

      if (
        this.form.capacity === "" ||
        Number(this.form.capacity) <= 0 ||
        !Number.isInteger(Number(this.form.capacity))
      ) {
        newErrors.capacity = "Capacity must be a whole number greater than 0.";
      }

      this.errors = newErrors;

      return Object.keys(newErrors).length === 0;
    },

    submitForm() {
      if (!this.validateForm()) return;

      const sessionData = {
        name: this.form.name.trim(),
        coach: this.form.coach.trim(),
        date: this.form.date,
        time: this.form.time,
        capacity: Number(this.form.capacity),
      };

      this.$emit("add-session", sessionData);

      this.form = {
        name: "",
        coach: "",
        date: "",
        time: "",
        capacity: "",
      };

      this.errors = {};
    },
  },
};
</script>

<template>
  <form class="class-form" @submit.prevent="submitForm">
    <div class="form-intro">
      <p class="form-title">Plan your next workout session</p>
      <p class="form-copy">
        Add a class with the coach, date, time, and max participant count.
      </p>
    </div>

    <div class="form-group">
      <label for="name">Class Name</label>
      <input
        id="name"
        v-model="form.name"
        type="text"
        placeholder="e.g. Pilates"
      />
      <small v-if="errors.name" class="error">{{ errors.name }}</small>
    </div>

    <div class="form-group">
      <label for="coach">Coach</label>
      <input
        id="coach"
        v-model="form.coach"
        type="text"
        placeholder="e.g. Sarah"
      />
      <small v-if="errors.coach" class="error">{{ errors.coach }}</small>
    </div>

    <div class="form-row">
      <div class="form-group">
        <label for="date">Date</label>
        <input id="date" v-model="form.date" type="date" />
        <small v-if="errors.date" class="error">{{ errors.date }}</small>
      </div>

      <div class="form-group">
        <label for="time">Time</label>
        <input id="time" v-model="form.time" type="time" />
        <small v-if="errors.time" class="error">{{ errors.time }}</small>
      </div>
    </div>

    <div class="form-group">
      <label for="capacity">Capacity</label>
      <input
        id="capacity"
        v-model="form.capacity"
        type="number"
        min="1"
        placeholder="e.g. 20"
      />
      <small v-if="errors.capacity" class="error">{{ errors.capacity }}</small>
    </div>

    <button type="submit" class="btn-primary">Add Class to Schedule</button>
  </form>
</template>
