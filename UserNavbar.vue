<template>
  <nav class="navbar">
    <div class="navbar-left">
      <button class="toggle-btn" @click="$emit('toggle-sidebar')">
        <i class="fas fa-bars"></i>
      </button>
      <h2 class="logo">Admin Dashboard</h2>
      <div class="breadcrumb">
        <span v-for="(crumb, index) in breadcrumbs" :key="index">
          <router-link v-if="crumb.path" :to="crumb.path">{{ crumb.name }}</router-link>
          <span v-else>{{ crumb.name }}</span>
          <span v-if="index < breadcrumbs.length - 1" class="separator">/</span>
        </span>
      </div>
    </div>
    <div class="navbar-right">
      <div class="user-info">
        <span class="username">{{ currentUser.name }}</span>
        <div class="avatar">
          <i class="fas fa-user"></i>
        </div>
        <button @click="handleLogout" class="logout-btn">
          <i class="fas fa-sign-out-alt"></i>
          <span class="logout-text">Logout</span>
        </button>
      </div>
    </div>
  </nav>
</template>

<script>
export default {
  data() {
    return {
      currentUser: {
        name: 'Admin User',
        email: 'admin@example.com'
      },
      breadcrumbs: []
    }
  },
  watch: {
    $route() {
      this.updateBreadcrumbs()
    }
  },
  created() {
    this.updateBreadcrumbs()
  },
  methods: {
    updateBreadcrumbs() {
      const crumbs = []
      const matched = this.$route.matched
      
      matched.forEach((route, index) => {
        if (route.name && route.name !== 'Dashboard') {
          crumbs.push({
            name: this.formatName(route.name),
            path: index < matched.length - 1 ? route.path : null
          })
        }
      })
      
      this.breadcrumbs = crumbs
    },
    formatName(name) {
      return name.replace(/([A-Z])/g, ' $1').trim()
    },
    handleLogout() {
      localStorage.removeItem('authToken')
      this.$router.push('/login')
    }
  }
}
</script>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  height: 60px;
  background-color: #2c3e50;
  color: white;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  position: fixed;
  width: 100%;
  z-index: 1000;
}

.navbar-left {
  display: flex;
  align-items: center;
  flex-grow: 1;
}

.toggle-btn {
  background: none;
  border: none;
  color: white;
  font-size: 1.2rem;
  cursor: pointer;
  margin-right: 15px;
}

.logo {
  margin: 0;
  font-size: 1.2rem;
  margin-right: 30px;
}

.breadcrumb {
  font-size: 0.9rem;
}

.breadcrumb a {
  color: white;
  text-decoration: none;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

.separator {
  margin: 0 8px;
  color: rgba(255, 255, 255, 0.6);
}

.navbar-right {
  display: flex;
  align-items: center;
}

.user-info {
  display: flex;
  align-items: center;
}

.username {
  margin-right: 10px;
}

.avatar {
  width: 35px;
  height: 35px;
  border-radius: 50%;
  background-color: #3498db;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 15px;
}

.logout-btn {
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  font-size: 1rem;
  display: flex;
  align-items: center;
}

.logout-text {
  margin-left: 5px;
}

@media (max-width: 768px) {
  .logo {
    display: none;
  }
  
  .breadcrumb {
    display: none;
  }
  
  .logout-text {
    display: none;
  }
}
</style>