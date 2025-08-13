<template>
  <div class="signup-container">
    <div class="signup-form">
      <h2>Create Admin Account</h2>
      <form @submit.prevent="handleSignup">
        <div class="form-group">
          <label>Email</label>
          <input 
            type="email" 
            v-model="email" 
            required 
            placeholder="Enter your email"
            @blur="validateEmail"
          >
          <span class="error" v-if="emailError">{{ emailError }}</span>
        </div>
        <div class="form-group">
          <label>Password</label>
          <input 
            type="password" 
            v-model="password" 
            required 
            placeholder="Enter your password"
          >
        </div>
        <div class="form-group">
          <label>Confirm Password</label>
          <input 
            type="password" 
            v-model="confirmPassword" 
            required 
            placeholder="Confirm your password"
          >
          <span class="error" v-if="passwordError">{{ passwordError }}</span>
        </div>
        <button type="submit" :disabled="isLoading">
          {{ isLoading ? 'Creating account...' : 'Sign Up' }}
        </button>
        <p class="login-link">
          Already have an account? <router-link to="/login">Login</router-link>
        </p>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      email: '',
      password: '',
      confirmPassword: '',
      emailError: '',
      passwordError: '',
      isLoading: false,
      signupSuccess: false
    }
  },
  computed: {
    isFormValid() {
      return this.email && 
             this.password && 
             this.confirmPassword && 
             !this.emailError && 
             !this.passwordError
    }
  },
  methods: {
    validateEmail() {
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      if (!re.test(this.email)) {
        this.emailError = 'Please enter a valid email address'
      } else {
        this.emailError = ''
      }
    },
    validatePassword() {
      if (this.password !== this.confirmPassword) {
        this.passwordError = 'Passwords do not match'
      } else {
        this.passwordError = ''
      }
    },
    handleSignup() {
      this.validatePassword()
      if (!this.isFormValid) return
      
      this.isLoading = true
      // Simulate API call
      setTimeout(() => {
        this.isLoading = false
        this.signupSuccess = true
        
        // Clear form
        this.email = ''
        this.password = ''
        this.confirmPassword = ''
        
        // Show success message and redirect to login after 2 seconds
        setTimeout(() => {
          this.$router.push('/login')
        }, 2000)
      }, 1000)
    }
  },
  watch: {
    confirmPassword() {
      this.validatePassword()
    }
  }
}
</script>

<style scoped>
.signup-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #f5f5f5;
}

.signup-form {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 400px;
}

.form-group {
  margin-bottom: 1rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
}

input {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
}

button {
  width: 100%;
  padding: 0.75rem;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 1rem;
}

button:disabled {
  background-color: #cccccc;
}

.error {
  color: red;
  font-size: 0.8rem;
}

.login-link {
  margin-top: 1rem;
  text-align: center;
}
</style>