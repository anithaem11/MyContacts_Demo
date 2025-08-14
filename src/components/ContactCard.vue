<template>
  <div class="contacts-container">
    <div class="contact-details">
      <div class="card" v-for="card in paginatedContacts" :key="card.id.value">
        <img :src="card.picture.large" :alt="card.name.first" class="card-img" />
          <div class="card-info">
            <h3 class="card-name">{{ card.name.first + ' ' + card.name.last }}</h3>
            <p class="card-address">
              {{ card.location?.street?.number}} {{card.location?.street?.name}} <br>
              {{ card.location?.postcode }}{{ card.location?.state }}<br>
              {{ card.location?.country }}
            </p>
          </div>
      <div class="card-action">
          <button class="card-btn">Call {{ card.phone }}</button>
      </div>
    </div>
  </div>
  <div class="pagination" v-if="windowWidth > 431 && totalPages > 1">
    <button @click="prevPage" :disabled="currentPage === 1">Prev</button>
    <span>Page {{ currentPage }} of {{ totalPages }}</span>
    <button @click="nextPage" :disabled="currentPage === totalPages">Next</button>
  </div>
  </div>
</template>

<script>
export default{
    name: "ContactCard",
    props: {
    contactsList: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      currentPage: 1,
      itemsPerPage: 4, // Number of cards per page
      windowWidth: window.innerWidth
    };
  },
  computed: {
    totalPages() {
      return Math.ceil(this.contactsList.length / this.itemsPerPage);
    },
    paginatedContacts() {
      if (this.windowWidth <= 431) {
        return this.contactsList;
      }
      const start = (this.currentPage - 1) * this.itemsPerPage;
      return this.contactsList.slice(start, start + this.itemsPerPage);
    }
  },
  methods: {
    nextPage() {
      if (this.currentPage < this.totalPages) this.currentPage++;
    },
    prevPage() {
      if (this.currentPage > 1) this.currentPage--;
    },
    handleResize() {
      this.windowWidth = window.innerWidth;
      if (this.windowWidth <= 431) {
        this.currentPage = 1; 
      }
    }
  },
   mounted() {
    window.addEventListener("resize", this.handleResize);
  },
  beforeUnmount() {
    window.removeEventListener("resize", this.handleResize);
  }
};
</script>

<style>
:root {
  --orange: #EF8100;
  --orange-hover: #d46f00;
  --white: #fff;
  --shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.contact-details {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.card {
  flex: 1;
  display: flex;
  align-items: center;
  background: var(--white);
  border-radius: 12px;
  box-shadow: var(--shadow);
  padding: 20px 40px;
}

.card-img {
  border-radius: 50%;
  object-fit: cover;
}

.card-info {
  flex: 1;
}

.card-name {
  margin: 0;
  padding-bottom: 20px;
}

.card-address {
  margin: 0;
  font-size: 14px;
}

.card-action {
  width: 100%;
}

.card-btn {
  background: var(--orange);
  color: var(--white);
  border: none;
  border-radius: 6px;
  padding: 0.3rem 1rem;
  cursor: pointer;
  font-size: 14px;
  font-weight: bold;
  width: 100%;
}

.card-btn:hover {
  background-color: var(--orange-hover);
}

@media (max-width: 430px) {
  .card {
    flex: 1 1 100%;
    flex-direction: column;
    text-align: center;
  }

  .card-img {
    width: 80px;
    height: 80px;
    margin-bottom: 32px;
  }

  .card-address {
    padding-bottom: 20px;
  }
}

@media (min-width: 431px) and (max-width: 640px) {
  .contact-details {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .card {
    flex: 1 1 calc(50% - 1rem);
    box-sizing: border-box;
    flex-direction: column;
    text-align: center;
  }

  .card-img {
    width: 80px;
    height: 80px;
    margin-bottom: 32px;
  }

  .card-address {
    padding-bottom: 20px;
  }
}

@media (min-width: 641px) and (max-width: 768px) {
  .contact-details {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .card {
    display: grid;
    grid-template-columns: auto 1fr auto;
    gap: 40px;
    align-items: end;
  }

  .card-img {
    width: 90%;
    height: 90px;
    border-radius: 50%;
    object-fit: cover;
  }

  .card-info {
    display: grid;
    gap: 5px;
  }

  .card-name,
  .card-address {
    text-align: left;
  }

  .card-btn {
    border-radius: 5px;
    padding: 5px 15px;
    width: 200px;
    display: flex;
    justify-content: center;
    white-space: nowrap;
  }
}

@media (min-width: 768px) {
  .contact-details {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
  justify-items: center;
}

.card {
  display: grid;
  width: 70%;
  grid-template-columns: 40px auto auto;
  grid-template-columns: auto 1fr auto;
  gap: 40px;
  align-items: end;
  background: #fff;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0px 4px 10px rgba(0,0,0,0.1);
}

/* .card-img {
  border-radius: 50%;
  object-fit: cover;
  width: 90px;
  height: 90px;
} */

.card-info {
  display: grid;
  gap: 5px;
}

.card-info h2 {
  margin: 0 0 10px 0;
}

.card-name{
    text-align: left;
    font-size: 20px
}

.card-address {
    text-align: left;
    font-size: 18px
}

.card-btn {
  background-color: #EF8100;
  color: white;
  font-size: 20px;
  border: none;
  border-radius: 5px;
  padding: 15px 15px;
  font-weight: bold;
  cursor: pointer;
  white-space: nowrap;
  width: 200px;
  display: flex;
  justify-content: center
}
.card-btn:hover {
  background-color: #d46f00;
}

select {
  font-size: 16px;
  padding: 8px 12px;
  border-radius: 6px;
  border: 1px solid #ccc;
  background-color: white;
  cursor: pointer;
}
}
  .pagination {
    margin-top: 1rem;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 1rem;
  }
  .pagination button {
    background-color: var(--orange);
    color: var(--white);
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    font-weight: bold;
  }
  .pagination button:disabled {
    background-color: #ccc;
    cursor: not-allowed;
  }
</style>
