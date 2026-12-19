<script setup lang="ts">
import { ref } from 'vue'
import InputField from '../components/InputField.vue'
import ChatItem from '../components/ChatItem.vue'
import LoadingSpinner from '../components/LoadingSpinner.vue'
import Toast from '../components/Toast.vue'
import { useChatStore } from '../stores/ChatStore'
import { ChatClientStatus } from '../enums/chat'

const url = ref('')
const slot = ref('')
const password = ref('')
const message = ref('')
const chatStore = useChatStore()
chatStore.initialize()

async function sendMessage(e: Event) {
  e.preventDefault()
  chatStore.sendMessage(message.value)
  message.value = ''
}

async function resetConnection() {
  await chatStore.resetConnection()
}
</script>

<template>
  <div class="chat-log">
    <ChatItem v-for="message in chatStore.chatLog" :id="message.id" :message="message" />
  </div>
  <Toast
    v-if="chatStore.status == ChatClientStatus.ERRORED"
    title="Failed to connect to Archipelago"
    :text="chatStore.errorMessage"
    @close="resetConnection"
  />
  <form
    class="chat-input"
    v-if="chatStore.status == ChatClientStatus.CONNECTED"
    @submit="sendMessage"
  >
    <InputField name="message" v-model="message" />
    <div class="form-footer">
      <button name="message" type="submit">Say</button>
      <button
        name="disconnect"
        type="button"
        class="disconnect-button"
        @click="resetConnection"
      >
        Disconnect
      </button>
    </div>
  </form>
  <form class="chat-input" @submit.prevent="() => chatStore.connect(url, slot, password)" v-else>
    <InputField name="url" label="URL" v-model="url" />
    <InputField name="slot" label="Slot" v-model="slot" />
    <InputField name="password" label="Password" v-model="password" />
    <div class="form-footer">
      <LoadingSpinner v-if="chatStore.status == ChatClientStatus.CONNECTING" />
      <button name="connect" type="submit" v-else>Connect</button>
    </div>
  </form>
</template>

<style scoped>
.chat-log {
  background-color: #1d1f21;
  min-height: 100px;
  padding: 8px;
  border-radius: 3px;
}
.chat-input {
  display: grid;
  gap: 0 12px;
  grid-template-columns: max-content 1fr;
  flex-direction: column;
  align-items: center;
  margin: 8px 0;
}
button {
  margin: 0 4px;
  padding: 4px;
  background-color: #1d1f21;
  color: #efefef;
  border: 2px solid #1d1f21;
  border-radius: 3px;
}
button:hover {
  background-color: #2d2f31;
}
.form-footer {
  grid-column: 1 / -1;
  display: flex;
  justify-content: center;
}
.disconnect-button {
  background-color: red;
  border-color: red;
}
</style>
