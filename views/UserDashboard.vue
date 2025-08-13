<template>
  <div class="container mt-4">
    <h2 class="mb-4">User Management</h2>
    <UserTable :users="users" @edit="editUser" @delete="deleteUser" />
  </div>
</template>

<script>
import UserTable from '@/components/UsersTable.vue';

export default {
  components: { UserTable },
  data() {
    return {
      users: []
    };
  },
  created() {
    const allUsers = JSON.parse(localStorage.getItem('users')) || [];
    this.users = allUsers; // or filter by role: allUsers.filter(u => u.role === 'user')
  },
  methods: {
    deleteUser(user) {
      if (confirm(`Delete ${user.name}?`)) {
        this.users = this.users.filter(u => u.id !== user.id);
        localStorage.setItem('users', JSON.stringify(this.users));
      }
    },
    editUser(user) {
      alert(`You clicked edit for ${user.name}`);
      // Implement modal or edit functionality here
    }
  }
};
</script>
