<template>
  <div class="user-card">
    <img :src="user.avatar_url" :alt="user.login + ' avatar'" class="avatar" />
    <h2 class="name">{{ user.name || user.login }}</h2>
    <p v-if="user.bio" class="bio">{{ user.bio }}</p>
    <div class="stats">
      <span class="stat">👥 {{ user.followers }} followers</span>
      <span class="stat">📦 {{ user.public_repos }} repos</span>
    </div>
    <a :href="user.html_url" target="_blank" class="profile-link">
      View on GitHub →
    </a>
  </div>
</template>

<script setup lang="ts">
// GitHubUser is a "blueprint" — it describes what a GitHub user's data looks like.
interface GitHubUser {
  login: string
  avatar_url: string
  name: string | null
  bio: string | null
  followers: number
  public_repos: number
  html_url: string
}

// The "hand-me-down" from the parent: App.vue gives us a user object to display.
defineProps<{ user: GitHubUser }>()
</script>

<style scoped>
.user-card {
  background: #161b22;
  border: 2px solid #30363d;
  border-radius: 12px;
  padding: 24px;
  margin-top: 24px;
  text-align: center;
  color: #e6edf3;
}

.avatar {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 3px solid #58a6ff;
}

.name {
  margin: 12px 0 4px;
  font-size: 1.4rem;
}

.bio {
  color: #8b949e;
  margin: 8px 0 16px;
}

.stats {
  display: flex;
  justify-content: center;
  gap: 24px;
  margin-bottom: 16px;
}

.stat {
  font-size: 0.95rem;
  color: #8b949e;
}

.profile-link {
  color: #58a6ff;
  text-decoration: none;
  font-weight: 600;
}

.profile-link:hover {
  text-decoration: underline;
}
</style>
