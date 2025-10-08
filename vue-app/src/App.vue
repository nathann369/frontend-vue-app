<template>
  <div class="app">
    <h1>Online Lesson Booking App</h1>
    <!-- NAVIGATION -->
   <div class="nav">
      <button v-if="showCart" @click="showCart = false">
        ← Back to Lessons
      </button>
      <button v-else @click="showCart = true">
        🛒 Cart ({{ cart.length }})
      </button>
    </div>

    <!-- LESSON LIST -->
    <div v-if="!showCart">
      <div class="controls">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search lessons..."
      />

      <select v-model="sortBy">
        <option disabled value="">Sort by...</option>
        <option value="subject">Subject</option>
        <option value="location">Location</option>
        <option value="price">Price</option>
        <option value="spaces">Spaces</option>
      </select>

      <select v-model="sortOrder">
        <option value="asc">Ascending</option>
        <option value="desc">Descending</option>
      </select>
  </div>

  <div v-if="filteredLessons.length === 0">
    <p>No lessons match your search.</p>
  </div>

  <div v-else class="lesson-list">
    <div v-for="lesson in filteredLessons" :key="lesson._id" class="lesson-card">
      <h3>{{ lesson.subject }} </h3>
      <h1>{{ lesson.icon }}</h1>
      <p>Location: {{ lesson.location }}</p>
      <p>Price: £{{ lesson.price }}</p>
      <p>Spaces: {{ lesson.spaces }}</p>
      <button
        @click="addToCart(lesson)"
        :disabled="lesson.spaces === 0"
      >
        {{ lesson.spaces > 0 ? "Add to Cart" : "Sold Out" }}
      </button>
    </div>
  </div>
</div>


    <!-- CART VIEW -->
    <div v-else>
      <h2>Your Cart</h2>

      <div v-if="cart.length === 0">
        <p>Your cart is empty.</p>
      </div>

      <div v-else class="cart-list">
        <div v-for="(lesson, index) in cart" :key="index" class="cart-card">
          <h3>{{ lesson.subject }} {{ lesson.icon }}</h3>
          <p>Location: {{ lesson.location }}</p>
          <p>Price: £{{ lesson.price }}</p>
          <button @click="removeFromCart(index)">Remove</button>
        </div>
      </div>

      <div class="checkout">
      <h3>Checkout</h3>
       <div class="cart-total">
      <h3>Total: £{{ totalPrice }}</h3>
    </div>
      <form @submit.prevent="checkout">
        <label>
          Name:
          <input v-model="order.name" type="text" placeholder="Enter your name" required />
        </label>

        <label>
          Phone:
          <input v-model="order.phone" type="text" placeholder="Enter phone number" required />
        </label>

        <button type="submit" :disabled="cart.length === 0 || !validOrder">
          Place Order
        </button>
      </form>

      <p v-if="confirmationMsg" class="confirmation">{{ confirmationMsg }}</p>
    </div>
    </div>

  </div>
</template>

<script>
export default {
  data() {
    return {
      lessons: [],
      cart: [],
      showCart: false,
      order: { name: "", phone: "" },
      confirmationMsg: "",
      searchQuery: "",
      sortBy: "",
      sortOrder: "asc"
    };
  },
  computed: {
    validOrder() {
      const nameValid = /^[a-zA-Z ]+$/.test(this.order.name);
      const phoneValid = /^[0-9]+$/.test(this.order.phone);
      return nameValid && phoneValid;
    },
    totalPrice() {
      return this.cart.reduce((sum, lesson) => sum + lesson.price, 0);
    },
    filteredLessons() {
      let filtered = this.lessons;

      // 🔍 Search filter
      if (this.searchQuery) {
        const q = this.searchQuery.toLowerCase();
        filtered = filtered.filter(
          lesson =>
            lesson.subject.toLowerCase().includes(q) ||
            lesson.location.toLowerCase().includes(q)
        );
      }

      // ↕️ Sorting
      if (this.sortBy) {
        filtered = filtered.sort((a, b) => {
          let fieldA = a[this.sortBy];
          let fieldB = b[this.sortBy];

          // Case-insensitive sorting for text
          if (typeof fieldA === "string") fieldA = fieldA.toLowerCase();
          if (typeof fieldB === "string") fieldB = fieldB.toLowerCase();

          if (fieldA < fieldB) return this.sortOrder === "asc" ? -1 : 1;
          if (fieldA > fieldB) return this.sortOrder === "asc" ? 1 : -1;
          return 0;
        });
      }

      return filtered;
    }
  },
  methods: {
    async fetchLessons() {
      try {
        const res = await fetch("http://localhost:3000/lessons");
        const data = await res.json();
        this.lessons = data;
      } catch (err) {
        console.error("Failed to fetch lessons:", err);
      }
    },
    addToCart(lesson) {
      if (lesson.spaces > 0) {
        this.cart.push({ ...lesson });
        lesson.spaces--;
      }
    },
    removeFromCart(index) {
      const lesson = this.cart[index];
      const foundLesson = this.lessons.find(l => l._id === lesson._id);
      if (foundLesson) foundLesson.spaces++;
      this.cart.splice(index, 1);
    },
    async checkout() {
      if (!this.validOrder) {
        alert("Please enter a valid name and phone number.");
        return;
      }

      try {
        // 1️⃣ Create order payload
        const orderData = {
          name: this.order.name,
          phone: this.order.phone,
          lessons: this.cart
        };

        // 2️⃣ Send POST request to backend
        const res = await fetch("http://localhost:3000/orders", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(orderData)
        });

        const result = await res.json();

        if (res.ok) {
          // 3️⃣ Update spaces in DB
          for (const lesson of this.cart) {
            const newSpaces = lesson.spaces - 1;
            await fetch(`http://localhost:3000/lessons/${lesson._id}`, {
              method: "PUT",
              headers: { "Content-Type": "application/json" },
              body: JSON.stringify({ spaces: newSpaces })
            });
          }

          // 4️⃣ Clear cart + reset form
          this.cart = [];
          this.order = { name: "", phone: "" };
          this.confirmationMsg = "✅ Order placed successfully!";
        } else {
          alert("Order failed: " + result.error);
        }
      } catch (err) {
        console.error("Checkout failed:", err);
        alert("Something went wrong. Please try again.");
      }
    }
  },
  mounted() {
    this.fetchLessons();
  }
};
</script>


<style>
.app {
  max-width: 900px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
  padding: 2rem;
}
.nav {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
}
.lesson-list, .cart-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}
.lesson-card, .cart-card {
  background: #2c2929ff;
  padding: 1rem;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
button {
  background: #007bff;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  cursor: pointer;
}
button:disabled {
  background: #ccc;
  cursor: not-allowed;
}
.load-btn {
  margin-bottom: 1rem;
}
.checkout {
  margin-top: 2rem;
  background: #201f1fff;
  padding: 1rem;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}
.checkout form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.checkout input {
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 5px;
}
.confirmation {
  color: green;
  font-weight: bold;
  margin-top: 1rem;
}
.controls {
  display: flex;
  gap: 1rem;
  margin-bottom: 1rem;
}
.controls input,
.controls select {
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 5px;
}

</style>
