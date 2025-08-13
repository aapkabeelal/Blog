<template>
  <div class="modal-overlay" @click.self="$emit('close')">
    <div class="modal-content">
      <div class="modal-header">
        <h2>Manage Users</h2>
        <button class="close-btn" @click="$emit('close')">
          <i class="fas fa-times"></i>
        </button>
      </div>

      <table class="users-table">
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Role</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="user in users" :key="user.id">
            <td>{{ user.id }}</td>
            <td>{{ user.name }}</td>
            <td>{{ user.email }}</td>
            <td>{{ user.role }}</td>
            <td class="actions">
              <button @click="editUser(user)" class="edit-btn">
                <i class="fas fa-edit"></i>
              </button>
              <button @click="confirmDelete(user.id)" class="delete-btn">
                <i class="fas fa-trash"></i>
              </button>
            </td>
          </tr>
        </tbody>
      </table>

      <UserForm 
        v-if="showUserForm" 
        :user="currentUser" 
        @save="handleSave" 
        @cancel="showUserForm = false" 
      />

      <UserConfirmDialog 
        v-if="showConfirmDialog"
        message="Are you sure you want to delete this user?"
        @confirm="deleteUser"
        @cancel="showConfirmDialog = false"
      />
    </div>
  </div>
</template>

<script>
import UserForm from './UserForm.vue'
import UserConfirmDialog from './UserConfirmDialog.vue'

export default {
  components: { UserForm, UserConfirmDialog },
  data() {
    return {
      users: [
        { id: 1, name: 'Admin User', email: 'admin@example.com', role: 'admin' },
        { id: 2, name: 'Editor User', email: 'editor@example.com', role: 'editor' }
      ],
      showUserForm: false,
      showConfirmDialog: false,
      currentUser: null,
      userIdToDelete: null
    }
  },
  methods: {
    editUser(user) {
      this.currentUser = { ...user }
      this.showUserForm = true
    },
    confirmDelete(id) {
      this.userIdToDelete = id
      this.showConfirmDialog = true
    },
    deleteUser() {
      this.users = this.users.filter(u => u.id !== this.userIdToDelete)
      this.showConfirmDialog = false
    },
    handleSave(user) {
      if (user.id) {
        const index = this.users.findIndex(u => u.id === user.id)
        this.users.splice(index, 1, user)
      } else {
        this.users.push({
          ...user,
          id: Math.max(...this.users.map(u => u.id)) + 1
        })
      }
      this.showUserForm = false
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0,0,0,0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  width: 800px;
  max-width: 95%;
  max-height: 90vh;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0,0,0,0.15);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background-color: #2c3e50;
  color: white;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.3rem;
}

.close-btn {
  background: none;
  border: none;
  color: white;
  font-size: 1.2rem;
  cursor: pointer;
}

.users-table {
  width: 100%;
  border-collapse: collapse;
}

.users-table th, .users-table td {
  padding: 12px 15px;
  text-align: left;
  border-bottom: 1px solid #eee;
}

.users-table th {
  background-color: #f8f9fa;
  font-weight: 500;
}

.actions {
  display: flex;
  gap: 8px;
}

.edit-btn, .delete-btn {
  padding: 6px 10px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
}

.edit-btn {
  background-color: #3498db;
  color: white;
}

.delete-btn {
  background-color: #e74c3c;
  color: white;
}
</style>