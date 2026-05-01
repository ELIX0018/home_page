<template>
  <div class="profile-card">
    <!-- 头像 -->
    <div class="avatar-container">
      <div 
        v-if="config.avatar" 
        class="avatar"
        :style="{ backgroundImage: `url(${config.avatar})` }"
      ></div>
      <div v-else class="avatar default-avatar">
        <span>{{ config.name ? config.name.charAt(0) : 'U' }}</span>
      </div>
    </div>
    
    <!-- 用户名 -->
    <h1 class="name">{{ config.name || '用户名' }}</h1>
    
    <!-- 职位/描述 -->
    <p class="title">{{ config.title || '个人描述' }}</p>
    
    <!-- 个人简介 -->
    <p v-if="config.bio" class="bio">{{ config.bio }}</p>
    
    <!-- 社交链接 -->
    <div v-if="config.socialLinks && config.socialLinks.length > 0" class="social-links">
      <a 
        v-for="(link, index) in config.socialLinks" 
        :key="index"
        :href="link.url"
        target="_blank"
        rel="noopener noreferrer"
        class="social-link"
      >
        {{ link.name }}
      </a>
    </div>
  </div>
</template>

<script setup>
defineProps({
  config: {
    type: Object,
    default: () => ({})
  }
})
</script>

<style scoped>
.profile-card {
  max-width: 500px;
  width: 100%;
  padding: 40px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-radius: 24px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  text-align: center;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.profile-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.avatar-container {
  margin-bottom: 24px;
}

.avatar {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  margin: 0 auto;
  background-size: cover;
  background-position: center;
  border: 3px solid rgba(255, 255, 255, 0.5);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
}

.default-avatar {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 48px;
  font-weight: 600;
  color: white;
}

.name {
  font-size: 32px;
  font-weight: 700;
  color: white;
  margin-bottom: 12px;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}

.title {
  font-size: 18px;
  font-weight: 400;
  color: rgba(255, 255, 255, 0.85);
  margin-bottom: 20px;
  text-shadow: 0 1px 5px rgba(0, 0, 0, 0.1);
}

.bio {
  font-size: 14px;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.75);
  margin-bottom: 24px;
  text-align: left;
  padding: 16px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

.social-links {
  display: flex;
  justify-content: center;
  gap: 16px;
  flex-wrap: wrap;
}

.social-link {
  padding: 10px 24px;
  background: rgba(255, 255, 255, 0.15);
  color: white;
  text-decoration: none;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.social-link:hover {
  background: rgba(255, 255, 255, 0.25);
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

/* 响应式设计 */
@media (max-width: 640px) {
  .profile-card {
    padding: 30px 20px;
    margin: 0 10px;
  }
  
  .avatar {
    width: 100px;
    height: 100px;
  }
  
  .name {
    font-size: 26px;
  }
  
  .title {
    font-size: 16px;
  }
  
  .bio {
    font-size: 13px;
  }
}
</style>
