<template>
  <div class="app">
    <h1>GitHub Scout</h1>
    <p class="subtitle">Search for any GitHub user</p>

    <!-- SearchBar raises its hand (@found) when it gets data back from GitHub -->
    <SearchBar @found="showUser" />

    <!-- UserProfile only appears when we have a user to show -->
    <UserProfile v-if="selectedUser" :user="selectedUser" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SearchBar from './components/SearchBar.vue'
import UserProfile from './components/UserProfile.vue'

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

// selectedUser is a "display board" — starts empty, gets filled when SearchBar finds someone.
const selectedUser = ref<GitHubUser | null>(null)

// showUser is called when SearchBar says "I found someone!"
// It puts the user data on the display board so UserProfile can show it.
const showUser = (user: GitHubUser): void => {
  selectedUser.value = user
}
</script>

<style scoped>
.app {
  max-width: 500px;
  margin: 60px auto;
  text-align: center;
  font-family: sans-serif;
  color: #e6edf3;
}

h1 {
  font-size: 2rem;
  margin-bottom: 4px;
}

.subtitle {
  color: #8b949e;
  margin-top: 0;
  margin-bottom: 24px;
}
</style>
