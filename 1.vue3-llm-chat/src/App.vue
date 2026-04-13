<script setup lang="ts">
import { ref } from 'vue'

const inputText = ref('')
const msgList = ref<{ content: string; isSelf: boolean }[]>([
  { content: '你好！我是翻译助手，输入中文我会帮你翻译成英文', isSelf: false }
])

const loading = ref(false)

// 发送请求调用你的 FastAPI 后端
const sendMsg = async () => {
  const content = inputText.value.trim()
  if (!content || loading.value) return

  msgList.value.push({ content, isSelf: true })
  inputText.value = ''
  loading.value = true

  try {
    const res = await fetch('http://localhost:8000/lanchainServer/invoke', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      // ✅ 这里是重点！！！
      body: JSON.stringify({
        input: {
          input: content
        }
      })
    })

    const data = await res.json()
    const answer = data.output

    msgList.value.push({
      content: answer,
      isSelf: false
    })
  } catch (err) {
    msgList.value.push({ content: '请求失败', isSelf: false })
  } finally {
    loading.value = false
  }
}

// 回车发送
const handleEnter = (e: KeyboardEvent) => {
  if (e.key === 'Enter') sendMsg()
}
</script>

<template>
  <div class="container">
    <div class="chat_box">
      <div class="msg" :class="{ self: item.isSelf }" v-for="(item, idx) in msgList" :key="idx">
        {{ item.content }}
      </div>
      <div v-if="loading" class="loading">AI 翻译中...</div>
    </div>

    <div class="input_box">
      <input v-model="inputText" placeholder="请输入中文..." @keyup="handleEnter" />
      <button @click="sendMsg" :disabled="loading">发送</button>
    </div>
  </div>
</template>

<style scoped>
.container {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f5f5f5;
}

.chat_box {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.msg {
  max-width: 75%;
  padding: 10px 14px;
  border-radius: 10px;
  background: #e9e9eb;
  align-self: flex-start;
}

.msg.self {
  background: #42b983;
  color: white;
  align-self: flex-end;
}

.input_box {
  height: 60px;
  display: flex;
  padding: 10px;
  gap: 10px;
  background: white;
}

input {
  flex: 1;
  padding: 0 15px;
  border: 1px solid #ddd;
  border-radius: 10px;
  outline: none;
}

button {
  padding: 0 20px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 10px;
}

.loading {
  color: #666;
  font-size: 14px;
  padding: 5px 0;
}
</style>
