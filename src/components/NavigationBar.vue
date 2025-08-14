<template>
<header>
  <div class="left">
    <label class="title-header">My Contacts</label>
  </div>
  <div class="right">
    <select v-model="sortOrder" @change="sortContacts">
      <option value="asc">Ascending</option>
      <option value="desc">Descending</option>
    </select>
  </div>
</header>
</template>
<script>
import { Array } from 'core-js';``

export default {
  name: 'NavigationBar',
   props: {
    contactsList: {
      type: Array,
      default: () => []
    }
  },
  data() {
    return {
      sortOrder: "asc",
    };
  }, 
  methods: {
    sortContacts() {
      let sorted = [...this.contactsList].sort((a, b) => {
        return this.sortOrder === "asc"
          ? a.name.first.localeCompare(b.name.first)
          : b.name.first.localeCompare(a.name.first);
      });
      this.$emit("sorted", sorted);
    }
  },
  mounted() {
    this.sortContacts();
  },
}
</script>

<style>
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: auto;
  color: #EF8100;
  padding: 10px 10px;
}
.title-header {
  font-size: 32px;
}
</style>