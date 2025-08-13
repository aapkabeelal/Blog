<template>
  <div class="blog-posts">
    <div class="header">
      <h2>Blog Posts</h2>
      <div class="controls">
        <div class="search-box">
          <input 
            v-model="searchQuery" 
            placeholder="Search blog posts..."
            @input="searchPosts"
          >
          <i class="fas fa-search"></i>
        </div>
        <button class="add-btn" @click="openBlogForm">
          <i class="fas fa-plus"></i> Add Blog Post
        </button>
      </div>
    </div>

    <div class="blog-grid">
      <div 
        v-for="post in filteredPosts" 
        :key="post.id" 
        class="blog-card"
        @click="viewBlogPost(post.id)"
      >
        <div class="blog-image">
          <img v-if="post.image" :src="post.image" alt="Blog post image">
          <div v-else class="image-placeholder">
            <i class="fas fa-image"></i>
          </div>
        </div>
        <div class="blog-content">
          <h3>{{ post.title }}</h3>
          <p>{{ truncateContent(post.content) }}</p>
          <div class="blog-actions">
            <button @click.stop="editBlogPost(post)" class="edit-btn">
              <i class="fas fa-edit"></i> Edit
            </button>
            <button @click.stop="confirmDelete(post.id)" class="delete-btn">
              <i class="fas fa-trash"></i> Delete
            </button>
          </div>
        </div>
      </div>
    </div>

    <BlogPostForm 
      v-if="showBlogForm" 
      :blog="currentBlog" 
      @save="handleSaveBlog" 
      @cancel="closeBlogForm" 
    />

  </div>
</template>

<script>
import BlogPostForm from '@/components/BlogPostForm.vue'

export default {
  components: { BlogPostForm},
  data() {
    return {
      blogPosts: [
        {
          id: 1,
          title: 'Getting Started with Vue',
          content: 'Learn how to build applications with Vue.js framework...',
          image: 'https://via.placeholder.com/400x300?text=Vue+Blog'
        },
        {
          id: 2,
          title: 'Advanced Vue Techniques',
          content: 'Explore advanced patterns and techniques in Vue.js...',
          image: ''
        }
      ],
      searchQuery: '',
      filteredPosts: [],
      showBlogForm: false,
      showConfirmDialog: false,
      currentBlog: null,
      blogIdToDelete: null
    }
  },
  created() {
    this.filteredPosts = [...this.blogPosts]
  },
  methods: {
    truncateContent(content) {
      return content.length > 100 ? content.substring(0, 100) + '...' : content
    },
    searchPosts() {
      if (!this.searchQuery) {
        this.filteredPosts = [...this.blogPosts]
        return
      }
      const query = this.searchQuery.toLowerCase()
      this.filteredPosts = this.blogPosts.filter(post => 
        post.title.toLowerCase().includes(query) || 
        post.content.toLowerCase().includes(query)
      )
    },
    viewBlogPost(id) {
      this.$router.push(`/blog/${id}`)
    },
    openBlogForm() {
      this.currentBlog = null
      this.showBlogForm = true
    },
    editBlogPost(blog) {
      this.currentBlog = { ...blog }
      this.showBlogForm = true
    },
    closeBlogForm() {
      this.showBlogForm = false
    },
    confirmDelete(id) {
      this.blogIdToDelete = id
      this.showConfirmDialog = true
    },
    deleteBlogPost() {
      this.blogPosts = this.blogPosts.filter(post => post.id !== this.blogIdToDelete)
      this.filteredPosts = this.filteredPosts.filter(post => post.id !== this.blogIdToDelete)
      this.showConfirmDialog = false
    },
    handleSaveBlog(blog) {
      if (blog.id) {
        const index = this.blogPosts.findIndex(p => p.id === blog.id)
        this.blogPosts.splice(index, 1, blog)
      } else {
        const newBlog = {
          ...blog,
          id: Math.max(...this.blogPosts.map(p => p.id)) + 1
        }
        this.blogPosts.unshift(newBlog)
      }
      this.searchPosts()
      this.closeBlogForm()
    }
  }
}
</script>

<style scoped>
.blog-posts {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
  flex-wrap: wrap;
  gap: 15px;
}

.controls {
  display: flex;
  align-items: center;
  gap: 15px;
}

.search-box {
  position: relative;
}

.search-box input {
  padding: 8px 15px 8px 35px;
  border: 1px solid #ddd;
  border-radius: 4px;
  width: 250px;
}

.search-box i {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: #95a5a6;
}

.add-btn {
  background-color: #3498db;
  color: white;
  padding: 8px 15px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

.blog-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.blog-card {
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
}

.blog-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.blog-image {
  height: 180px;
  background-color: #f8f9fa;
  display: flex;
  align-items: center;
  justify-content: center;
}

.blog-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-placeholder {
  color: #ddd;
  font-size: 3rem;
}

.blog-content {
  padding: 15px;
}

.blog-content h3 {
  margin: 0 0 10px;
  color: #2c3e50;
}

.blog-content p {
  color: #7f8c8d;
  margin-bottom: 15px;
  line-height: 1.5;
}

.blog-actions {
  display: flex;
  gap: 10px;
}

.edit-btn, .delete-btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 5px;
}

.edit-btn {
  background-color: #f39c12;
  color: white;
}

.delete-btn {
  background-color: #e74c3c;
  color: white;
}
</style>