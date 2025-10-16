<template>
  <div class="container">
    <h1>Card Form</h1>
    <form @submit.prevent="handleSubmit">
      <div>
        <label>Cardholder Name</label>
        <input v-model="form.name" placeholder="David Ghost" />
        <span v-if="errors.name">{{ errors.name }}</span>
      </div>
      <div>
        <label>Card Number</label>
        <input v-model="form.number" placeholder="1234567812345678" />
        <span v-if="errors.number">{{ errors.number }}</span>
      </div>
      <div>
        <label>Expiry</label>
        <input v-model="form.expiry" placeholder="12/25" />
        <span v-if="errors.expiry">{{ errors.expiry }}</span>
      </div>
      <div>
        <label>CVC</label>
        <input type="password" v-model="form.cvc" placeholder="321" />
        <span v-if="errors.cvc">{{ errors.cvc }}</span>
      </div>
      <button type="submit">Send</button>
    </form>

    <table v-if="submittedData.length">
      <thead>
        <tr>
          <th>Name</th>
          <th>Number</th>
          <th>Expiry</th>
          <th>CVC</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(data, index) in submittedData" :key="index">
          <td>{{ data.name }}</td>
          <td>{{ data.number }}</td>
          <td>{{ data.expiry }}</td>
          <td>{{ data.cvc }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: {
        name: "",
        number: "",
        expiry: "",
        cvc: ""
      },
      errors: {},
      submittedData: []
    };
  },
  methods: {
    validate() {
      const errors = {};
      if (!/^[a-zA-Z]+\s[a-zA-Z]+$/.test(this.form.name)) {
        errors.name = "Enter first and last name using letters only.";
      }
      if (!/^\d{16}$/.test(this.form.number)) {
        errors.number = "Card number must be 16 digits.";
      }
      if (!/^\d{2}\/\d{2}$/.test(this.form.expiry)) {
        errors.expiry = "Use MM/YY format.";
      } else {
        const [mm, yy] = this.form.expiry.split("/").map(Number);
        const now = new Date();
        const validMonth = mm >= 1 && mm <= 12;
        const currentYear = now.getFullYear() % 100;
        const validYear = yy >= currentYear;
        if (!validMonth || !validYear) {
          errors.expiry = "Invalid expiry date.";
        }
      }
      if (!/^\d{3}$/.test(this.form.cvc)) {
        errors.cvc = "CVC must be 3 digits.";
      }
      this.errors = errors;
      return Object.keys(errors).length === 0;
    },
    handleSubmit() {
      if (this.validate()) {
        this.submittedData.push({ ...this.form });
        this.form = { name: "", number: "", expiry: "", cvc: "" };
      }
    }
  }
};
</script>

<style>
.container {
  max-width: 500px;
  margin: auto;
}
form > div {
  margin-bottom: 10px;
}
input {
  width: 100%;
  padding: 8px;
  margin-top: 4px;
}
span {
  color: red;
  font-size: 0.9em;
}
table {
  margin-top: 20px;
  width: 100%;
  border-collapse: collapse;
}
th, td {
  border: 1px solid #ccc;
  padding: 8px;
  text-align: left;
}
</style>