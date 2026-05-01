<template>
  <div class="message-board">
    <div class="board-container">
      <h3 class="board-title">留言板</h3>
      
      <div class="input-area">
        <textarea 
          v-model="newMessage" 
          placeholder="写下你想说的话..."
          class="message-input"
          :disabled="isSubmitting"
          @keydown.ctrl.enter="submitMessage"
        ></textarea>
        
        <button 
          @click="submitMessage" 
          :disabled="isSubmitting || !newMessage.trim()"
          class="submit-btn"
        >
          {{ isSubmitting ? '发送中...' : '发送' }}
        </button>
      </div>
      
      <div v-if="errorMessage" class="error-message">
        {{ errorMessage }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const emit = defineEmits(['message-added'])

const newMessage = ref('')
const isSubmitting = ref(false)
const errorMessage = ref('')

const submitMessage = async () => {
  const content = newMessage.value.trim()
  
  if (!content) {
    errorMessage.value = '留言内容不能为空'
    setTimeout(() => {
      errorMessage.value = ''
    }, 3000)
    return
  }
  
  if (content.length > 200) {
    errorMessage.value = '留言内容不能超过200字'
    setTimeout(() => {
      errorMessage.value = ''
    }, 3000)
    return
  }
  
  isSubmitting.value = true
  errorMessage.value = ''
  
  try {
    const response = await axios.post('/api/messages', {
      content: content
    })
    
    emit('message-added', response.data)
    newMessage.value = ''
    
  } catch (error) {
    errorMessage.value = error.response?.data?.error || '发送失败，请重试'
    setTimeout(() => {
      errorMessage.value = ''
    }, 3000)
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
.message-board {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 20;
  padding: 20px;
}

.board-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.board-title {
  font-size: 18px;
  font-weight: 600;
  color: white;
  margin-bottom: 16px;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}

.input-area {
  display: flex;
  gap: 12px;
}

.message-input {
  flex: 1;
  min-height: 44px;
  max-height: 120px;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  color: white;
  font-size: 14px;
  font-family: inherit;
  resize: vertical;
  transition: all 0.3s ease;
  outline: none;
}

.message-input::placeholder {
  color: rgba(255, 255, 255, 0.5);
}

.message-input:focus {
  background: rgba(255, 255, 255, 0.2);
  border-color: rgba(255, 255, 255, 0.4);
}

.message-input:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.submit-btn {
  padding: 12px 24px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.5);
}

.submit-btn:active:not(:disabled) {
  transform: translateY(0);
}

.submit-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.error-message {
  margin-top: 12px;
  padding: 10px 16px;
  background: rgba(255, 77, 77, 0.2);
  border: 1px solid rgba(255, 77, 77, 0.4);
  border-radius: 8px;
  color: #ff9999;
  font-size: 13px;
  animation: shake 0.5s ease-in-out;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}

/* 响应式设计 */
@media (max-width: 640px) {
  .message-board {
    padding: 10px;
  }
  
  .board-container {
    padding: 15px;
  }
  
  .input-area {
    flex-direction: column;
  }
  
  .submit-btn {
    width: 100%;
  }
}
</style>
