<script setup>
import { ref, computed } from "vue";

const search = ref("");

const users = ref([
  { id: 1, name: "Shad" },
  { id: 2, name: "Rahul" },
  { id: 3, name: "Aman" },
]);

const filteredUsers = computed(() => {
  return users.value.filter(user =>
    user.name.toLowerCase().includes(search.value.toLowerCase())
  );
});
</script>

<template>
  <div class="wrap">
    <div class="search-box">
      <svg class="search-icon" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
      </svg>
      <input
        v-model="search"
        placeholder="Search users..."
        class="search-input"
        aria-label="Search users"
      />
      <button v-if="search" class="clear-btn" @click="search = ''" aria-label="Clear search">
        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
      </button>
    </div>

    <div class="table-wrap">
      <table class="table">
        <thead>
          <tr>
            <th class="th th--id">ID</th>
            <th class="th">Name</th>
          </tr>
        </thead>
        <tbody>
          <tr v-if="filteredUsers.length === 0">
            <td colspan="2" class="empty">No users found</td>
          </tr>
          <tr
            v-for="user in filteredUsers"
            :key="user.id"
            class="row"
          >
            <td class="td td--id">{{ user.id }}</td>
            <td class="td">{{ user.name }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <p class="count">{{ filteredUsers.length }} user{{ filteredUsers.length !== 1 ? 's' : '' }}</p>
  </div>
</template>

<style scoped>
.wrap {
  font-family: system-ui, sans-serif;
  max-width: 420px;
  margin: 2rem auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

/* Search */
.search-box {
  display: flex;
  align-items: center;
  gap: 8px;
  border: 0.5px solid #b4b2a9;
  border-radius: 10px;
  padding: 0 12px;
  background: #fff;
  transition: border-color 0.15s, box-shadow 0.15s;
}

.search-box:focus-within {
  border-color: #888780;
  box-shadow: 0 0 0 3px rgba(136,135,128,0.12);
}

.search-icon {
  color: #888780;
  flex-shrink: 0;
}

.search-input {
  flex: 1;
  border: none;
  outline: none;
  background: transparent;
  padding: 10px 0;
  font-size: 14px;
  color: #2c2c2a;
}

.search-input::placeholder { color: #b4b2a9; }

.clear-btn {
  background: none;
  border: none;
  cursor: pointer;
  color: #888780;
  display: flex;
  align-items: center;
  padding: 2px;
  border-radius: 4px;
  transition: color 0.12s;
}
.clear-btn:hover { color: #2c2c2a; }

/* Table */
.table-wrap {
  border: 0.5px solid #d3d1c7;
  border-radius: 10px;
  overflow: hidden;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.th {
  text-align: left;
  padding: 10px 16px;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #888780;
  background: #f1efe8;
  border-bottom: 0.5px solid #d3d1c7;
}

.th--id, .td--id {
  width: 60px;
  color: #b4b2a9;
}

.td {
  padding: 11px 16px;
  color: #2c2c2a;
  border-bottom: 0.5px solid #f1efe8;
}

.row:last-child .td { border-bottom: none; }

.row:hover .td { background: #f9f8f5; }

.empty {
  padding: 2rem;
  text-align: center;
  color: #b4b2a9;
  font-size: 13px;
}

/* Footer count */
.count {
  font-size: 12px;
  color: #b4b2a9;
  margin: 0;
  text-align: right;
  padding-right: 2px;
}
</style>