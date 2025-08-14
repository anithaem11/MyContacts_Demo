<template>
  <div v-if="loading" class="loader">Loading contacts...</div>
  <NavigationBar v-else :contactsList = "contacts.results"  @sorted="updateSortedContacts"/>
  <ContactCard :contactsList = "sortedContacts"/>
</template>

<script>
import ContactCard from './components/ContactCard.vue';
import axios from "axios";
import NavigationBar from './components/NavigationBar.vue'

export default {
  name: 'App',
  components: {
    NavigationBar,
    ContactCard,
  },
   data() {
    return {
      contacts: {},
      sortedContacts: [],
      loading: true
    };
  },
  mounted() {
    axios.get("https://api.randomuser.me/?results=30")
      .then(response => {
        this.contacts = response.data;
        console.log("contacts fetched:", this.contacts.results);
      })
      .catch(error => {
        console.error("Error fetching contacts:", error);
      }).finally(() => {
        this.loading = false;
      });
  },
  methods: {
    updateSortedContacts(sortedList) {
      this.sortedContacts = sortedList;
    }
  }
}
</script>

<style lang="scss">
  html {
  background: #F5F5F5;
    height:100%;
    margin:0px;
  }
  #app {
    font-family: 'open-sans', sans-serif;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    text-align: center;
    color: #2c3e50;
    
  }
  .loader {
    text-align: center;
    font-size: 1.2rem;
    padding: 1rem;
  }
</style>
