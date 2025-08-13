<template>
  <aside class="sidebar" :class="{ 'collapsed': isCollapsed }">
    <div class="sidebar-menu">
      <div class="menu-section">
        <div class="section-title" v-if="!isCollapsed">Management</div>
        <router-link 
          v-for="item in menuItems" 
          :key="item.path"
          :to="item.path" 
          class="menu-item" 
          :class="{ 'active': isActive(item.path) }"
          active-class="active"
        >
          <i :class="item.icon"></i>
          <span class="menu-text">{{ item.title }}</span>
          <span class="active-indicator"></span>
        </router-link>
      </div>
    </div>
  </aside>
</template>

<script>
export default {
  props: {
    isCollapsed: Boolean,
    activeRoute: String
  },
  data() {
    return {
      menuItems: [
        { 
          path: '/dashboard/users', 
          title: 'Users', 
          icon: 'fas fa-users',
          activeRoutes: ['/dashboard/users', '/dashboard/users/create', '/dashboard/users/edit']
        },
        { 
          path: '/dashboard/posts', 
          title: 'Blog Posts', 
          icon: 'fas fa-newspaper',
          activeRoutes: ['/dashboard/posts', '/dashboard/posts/create', '/dashboard/posts/edit']
        }
      ]
    }
  },
  methods: {
    isActive(path) {
      const item = this.menuItems.find(i => i.path === path);
      if (item) {
        return item.activeRoutes.includes(this.activeRoute);
      }
      return false;
    }
  }
}
</script>

<style scoped>
.sidebar {
  width: 250px;
  background-color: #2c3e50;
  color: white;
  position: fixed;
  height: calc(100vh - 60px);
  transition: width 0.3s ease;
  overflow-y: auto;
  z-index: 100;
}

.sidebar.collapsed {
  width: 64px;
}

.sidebar-menu {
  padding: 20px 0;
}

.menu-section {
  margin-bottom: 20px;
}

.section-title {
  padding: 10px 20px;
  font-size: 0.8rem;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.6);
  letter-spacing: 1px;
}

.menu-item {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  color: #ecf0f1;
  text-decoration: none;
  transition: all 0.3s;
  position: relative;
}

.menu-item:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.menu-item.active {
  background-color: #3498db;
  color: white;
}

.menu-item i {
  font-size: 1.2rem;
  margin-right: 15px;
  min-width: 20px;
  text-align: center;
}

.menu-text {
  white-space: nowrap;
  flex-grow: 1;
}

.active-indicator {
  display: none;
}

.sidebar.collapsed .menu-text,
.sidebar.collapsed .section-title {
  display: none;
}

.sidebar.collapsed .menu-item {
  justify-content: center;
  padding: 12px 0;
}

.sidebar.collapsed .menu-item i {
  margin-right: 0;
}

@media (max-width: 768px) {
  .sidebar {
    width: 0;
  }
  
  .sidebar.collapsed {
    width: 0;
  }
}
</style>