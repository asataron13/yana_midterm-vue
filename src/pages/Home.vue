<template>
  <div>
    <h2>Book Search</h2>

    <form @submit.prevent="handleSubmit">
      <label for="search">Book Title:</label>
      <input v-model="query" type="text" id="search" required />
      <button type="submit" :disabled="loading">
        {{ loading ? "Searching..." : "Search" }}
      </button>
    </form>

    <div v-if="books.length">
      <h3>Results:</h3>
      <ul>
        <li v-for="book in books" :key="book.id">
          <img
            :src="
              book.volumeInfo.imageLinks?.thumbnail ||
              'https://via.placeholder.com/100'
            "
            alt="Book cover"
            width="100"
          />
          <div>
            <strong>{{ book.volumeInfo.title }}</strong
            ><br />
            <small>{{
              book.volumeInfo.authors?.join(", ") || "Unknown author"
            }}</small>
          </div>
        </li>
      </ul>
    </div>

    <p v-if="message">{{ message }}</p>
  </div>
</template>

<script setup>
import { ref } from "vue";

const query = ref("");
const books = ref([]);
const loading = ref(false);
const message = ref("");

const handleSubmit = async () => {
  if (!query.value.trim()) return;

  loading.value = true;
  books.value = [];
  message.value = "";

  try {
    const res = await fetch(
      `https://www.googleapis.com/books/v1/volumes?q=${encodeURIComponent(
        query.value
      )}`
    );
    const data = await res.json();
    books.value = data.items || [];
    if (!books.value.length) {
      message.value = "No results found.";
    }
  } catch (err) {
    message.value = "Error fetching data.";
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
input {
  margin: 0.5em 0;
  padding: 0.4em;
  width: 200px;
}

button {
  margin-left: 0.5em;
  padding: 0.4em 1em;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  align-items: center;
  margin: 1em 0;
  gap: 1em;
}
</style>
