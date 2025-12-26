<script>
import { ref, reactive } from 'vue';

const posts = ref([]);
const post = reactive({
  title: '',
  content: '',
});

const clickToMe = () => {
  posts.value.unshift({
    title: post.title,
    content: post.content,
  });

  post.title = '';
  post.content = '';
};

export default {
  setup() {
    return {
      posts,
      post,
      clickToMe,
    };
  },
};
</script>

<template>
  <div class="w-1/2 mx-auto p-4">
    <div class="bg-white border border-gray-200 p-4 mb-8">
      <div class="mb-4">
        <input
          v-model="post.title"
          type="text"
          placeholder="Название"
          class="p-4 border border-gray-200 w-full"
        />
      </div>
      <div class="mb-4">
        <textarea
          v-model="post.content"
          placeholder="Текст поста"
          class="p-4 border border-gray-200 w-full"
        ></textarea>
      </div>
      <div>
        <a
          @click.prevent="clickToMe"
          class="inline-block px-3 py-2 bg-sky-600 text-white cursor-pointer"
          href="#"
          >Store Post</a
        >
      </div>
    </div>

    <div v-for="(item, index) in posts" :key="index" class="p-4 border-b">
      <h2 class="font-bold">{{ item.title }}</h2>
      <p>{{ item.content }}</p>
    </div>
  </div>
</template>
