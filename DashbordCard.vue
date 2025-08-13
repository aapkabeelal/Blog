<template>
  <div class="dashboard-card">
    <div class="card-content">
      <h3>{{ title }}</h3>
      <p class="card-value">{{ value }}</p>
    </div>
    <div class="card-icon">
      <span v-if="icon === 'users'">👥</span>
      <span v-else-if="icon === 'file-text'">📝</span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DashboardCard',
  props: {
    title: String,
    value: [String, Number],
    icon: String
  }
}
</script>

<style scoped>
.dashboard-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-radius: 8px;
  color: white;
  background-color: #4f46e5;
  margin-bottom: 1rem;
}

.card-content {
  flex: 1;
}

.card-value {
  font-size: 2rem;
  font-weight: 700;
  margin-top: 0.5rem;
}

.card-icon {
  font-size: 2.5rem;
  opacity: 0.8;
}
</style>