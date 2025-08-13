<template>
  <div class="blog-posts-page">
    <h2>All Blog Posts</h2>

    <div v-if="blogs.length" class="blog-grid">
      <div v-for="blog in blogs" :key="blog.id" class="blog-card">
        <h3>{{ blog.title }}</h3>
        <p>{{ blog.content.slice(0, 100) }}...</p>
        <router-link :to="'/blog/' + blog.id" class="read-more">Read More</router-link>
      </div>
    </div>
    <p v-else>No blogs available.</p>
  </div>
</template>

<script>
export default {
  name: 'BlogPosts',
  data() {
    return {
      blogs: []
    };
  },
  created() {
    const stored = localStorage.getItem('blogs');
    this.blogs = stored ? JSON.parse(stored) : [];
  }
};
</script>

<style scoped>
.blog-posts-page {
  padding: 20px;
}
.blog-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}
.blog-card {
  background: white;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  width: 300px;
}
.read-more {
  color: #3498db;
  text-decoration: underline;
  font-size: 0.9rem;
}
</style>
