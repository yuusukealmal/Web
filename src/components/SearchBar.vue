<template>
  <div class="search-bar">
    <!-- The text box: v-model is a "two-way radio" — whatever you type
         automatically syncs into the userName variable, and vice versa -->
    <input
      type="text"
      class="search-input"
      placeholder="Enter a GitHub username..."
      v-model="userName"
      @keyup.enter="handleSearch"
      :disabled="isLoading"
    />

    <!-- The button: when clicked, it calls handleSearch -->
    <button class="search-btn" @click="handleSearch" :disabled="isLoading">
      {{ isLoading ? 'Searching...' : 'Search' }}
    </button>
  </div>

  <!-- Error message: shows only when something goes wrong -->
  <p v-if="errorMsg" class="error-msg">{{ errorMsg }}</p>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// GitHubUser is a "blueprint" — describes what a GitHub user's data looks like.
interface GitHubUser {
  login: string
  avatar_url: string
  name: string | null
  bio: string | null
  followers: number
  public_repos: number
  html_url: string
}

// userName is a "box" that holds whatever you type.
const userName = ref<string>('')

// isLoading is a "spinner box" — true means "we're waiting for GitHub to reply"
const isLoading = ref<boolean>(false)

// errorMsg is a "warning sign" — only shows when something goes wrong
const errorMsg = ref<string>('')

// emit is the child "raising its hand" to tell the parent: "I found a user!"
const emit = defineEmits<{
  found: [user: GitHubUser]
}>()

// handleSearch calls the GitHub API and shows the result on screen.
const handleSearch = async (): Promise<void> => {
  // Clear old errors and check for empty input
  errorMsg.value = ''

  const name = userName.value.trim()
  if (name === '') {
    errorMsg.value = 'Please type a username first!'
    return
  }

  // Turn on the spinner so the user knows we're working
  isLoading.value = true

  try {
    // Step 3: Call GitHub — like sending a waiter to the kitchen
    const response = await fetch(`https://api.github.com/users/${name}`)

    if (!response.ok) {
      // GitHub says "404" — user not found
      if (response.status === 404) {
        errorMsg.value = `No user found with the name "${name}". Check the spelling!`
      } else {
        errorMsg.value = 'GitHub is having trouble. Try again later.'
      }
      return
    }

    // Step 4: GitHub sends back the data — unpack it
    const user: GitHubUser = await response.json()

    // Step 5: Raise hand to tell the parent "show this user!"
    emit('found', user)
  } catch {
    // The internet is down or something else broke
    errorMsg.value = "Couldn't reach GitHub. Check your internet connection."
  } finally {
    // Turn off the spinner no matter what happened
    isLoading.value = false
  }
}
</script>

<style scoped>
.search-bar {
  display: flex;
  gap: 8px;
  justify-content: center;
}

.search-input {
  padding: 10px 14px;
  font-size: 1rem;
  background-color: #0d1117;
  color: #e6edf3;
  border: 2px solid #30363d;
  border-radius: 8px;
  width: 260px;
  outline: none;
  transition: border-color 0.2s;
}

.search-input::placeholder {
  color: #484f58;
}

.search-input:focus {
  border-color: #58a6ff;
}

.search-input:disabled {
  background-color: #161b22;
  cursor: not-allowed;
}

.search-btn {
  padding: 10px 20px;
  font-size: 1rem;
  background-color: #238636;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.search-btn:hover:not(:disabled) {
  background-color: #2ea043;
}

.search-btn:disabled {
  background-color: #1a5c2a;
  cursor: not-allowed;
}

.error-msg {
  text-align: center;
  margin-top: 12px;
  color: #f85149;
  font-size: 0.95rem;
}
</style>
