<template>
  <article
    class="message-item"
    role="listitem"
  >
    <v-avatar
      size="32"
      class="message-avatar"
    >
      <v-img
        :src="sender.thumb"
      />
    </v-avatar>

    <div class="message-body">
      <div class="message-heading">
        <span class="message-sender">{{ sender.username }}</span>
        <span class="message-time">{{ formattedTime }}</span>
      </div>

      <!-- Safe: processedText escapes all text and only allows base64 images. -->
      <!-- eslint-disable vue/no-v-html -->
      <div
        ref="content"
        class="message-content"
        v-html="processedText"
      />
      <!-- eslint-enable vue/no-v-html -->
    </div>
  </article>
</template>

<script>
import { mapGetters } from 'vuex';

const URL_PATTERN = /https?:\/\/[^\s<>"']+/g;
const IMAGE_PATTERN = /^data:image\/(png|jpeg|gif|webp);base64,[A-Za-z0-9+/=]+$/;

function escapeHtml(str) {
  return str
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

export default {
  name: 'MessageItem',

  props: {
    message: {
      type: Object,
      required: true,
    },
  },

  computed: {
    ...mapGetters('synclounge', [
      'GET_MESSAGES_USER_CACHE_USER',
    ]),

    sender() {
      return this.GET_MESSAGES_USER_CACHE_USER(this.message.senderId);
    },

    formattedTime() {
      if (!this.message.time) return '';
      const d = new Date(this.message.time);
      return d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    },

    processedText() {
      const text = this.message.text || '';
      if (IMAGE_PATTERN.test(text)) {
        return `<img src="${text}" class="chat-image" alt="Pasted image" />`;
      }
      const safe = escapeHtml(text);
      const emojiOnly = /^[\p{Emoji_Presentation}\p{Extended_Pictographic}\s]+$/u.test(safe.trim());
      const linked = safe.replace(URL_PATTERN, (url) => {
        const attrs = `href="${url}" target="_blank" rel="noopener noreferrer" class="chat-link"`;
        return `<a ${attrs}>${url}</a>`;
      });
      if (emojiOnly) return `<span class="chat-emoji">${linked}</span>`;
      return linked;
    },
  },

  mounted() {
    // A pasted image gains height after it loads. Keep a reader who was at the
    // bottom of the chat pinned there once the image appears.
    const img = this.$refs.content?.querySelector('img');
    if (!img || img.complete) return;
    const list = this.$el.closest('.chat-message-list');
    if (!list) return;
    const wasAtBottom = list.scrollHeight - list.scrollTop - list.clientHeight <= 50;
    img.addEventListener('load', () => {
      if (wasAtBottom) list.scrollTop = list.scrollHeight;
    }, { once: true });
  },
};
</script>

<style scoped>
.message-item {
  display: grid;
  grid-template-columns: 32px minmax(0, 1fr);
  gap: 8px;
  padding: 4px 12px;
}
.message-item + .message-item {
  border-top: 1px solid rgb(255 255 255 / 5%);
}
.message-avatar {
  align-self: start;
  margin-top: 2px;
  box-shadow: 0 0 0 2px rgb(229 160 13 / 50%);
}
.message-body { min-width: 0; }

.message-heading {
  min-height: 18px;
  line-height: 18px;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 4px 8px;
}

.message-sender {
  color: #f0a020;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 0.01em;
  min-width: 0;
  overflow-wrap: anywhere;
}

.message-time {
  color: rgb(255 255 255 / 40%);
  font-size: 11px;
  font-variant-numeric: tabular-nums;
  flex-shrink: 0;
  white-space: nowrap;
}

.message-content {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  font-size: 14px;
  line-height: 1.5;
  color: rgb(255 255 255 / 85%);
  margin: 2px 0 0;
}

.message-content :deep(.chat-image) {
  display: block;
  max-width: 100%;
  max-height: 300px;
  border-radius: 4px;
  margin-top: 4px;
}
.message-content :deep(.chat-emoji) {
  font-size: 25px;
  line-height: 1.2;
}
.message-content :deep(.chat-link) {
  color: inherit;
  text-decoration: underline;
  word-break: break-all;
}
.message-content :deep(.chat-link:hover) {
  opacity: 0.75;
}
</style>
