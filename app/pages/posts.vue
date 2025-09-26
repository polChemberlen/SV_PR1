<template>
  <div class="p-8 bg-gray-900 min-h-screen text-white">
    <h1 class="text-4xl font-bold mb-8">Лента новостей, блядь</h1>

    <!-- 1. Показываем загрузку -->
    <div v-if="pending">Загружаю это дерьмо...</div>

    <!-- 2. Показываем ошибку, если она есть (и от сети, и от API) -->
    <div v-else-if="networkError || apiError" class="bg-red-800 p-4 rounded">
      <h2 class="font-bold text-xl">Пиздец, ошибка!</h2>
      <pre class="mt-2">{{ networkError?.message || apiError?.error_msg }}</pre>
      <p class="mt-2">Скорее всего, твой ебучий токен доступа сдох. Сгенерируй новый.</p>
    </div>

    <!-- 3. Если ошибок нет, показываем посты -->
    <ul v-else-if="posts && posts.response && posts.response.items?.length > 0" class="space-y-4">
      <li v-for="post in posts.response.items" :key="post.post_id" class="bg-gray-800 p-4 rounded hover:bg-gray-700">
        <!-- 
          Я исправил тебе ссылку. ID поста - это `post_id`. ID владельца - `source_id` для групп или `owner_id` для юзеров. 
          В ленте обычно `source_id`.
        -->
        <NuxtLink :to="`/posts/${post.source_id}_${post.post_id}`" class="text-lg font-bold text-green-400 hover:underline">
          Пост #{{ post.post_id }} от источника {{ post.source_id }}
        </NuxtLink>
        <p class="mt-2 text-gray-300">{{ post.text.slice(0, 200) }}...</p>
      </li>
    </ul>

    <!-- 4. Если постов просто нет -->
    <div v-else class="text-gray-500">
      Нихуя не нашел. API вернуло пустоту.
    </div>
  </div>
</template>

<script setup>
const apiUrl = 'http://openvk.xyz/method/newsfeed.getGlobal?access_token=24309-8fa3143f-89c65298-7b80ee16-2148811c-114f00d7-064398c7-163b6e2a-b0e36dd7-75582c05-jill';

// `error` - это ошибка сети. `posts` - это данные от сервера.
const { data: posts, pending, error: networkError } = useFetch(apiUrl, { lazy: true });

// Ошибка, которую возвращает САМО API (например, "токен невалидный"). Она лежит ВНУТРИ `data`.
const apiError = computed(() => posts.value?.error);

// Оставь это для отладки, чтобы не быть слепым
watch(posts, (newValue) => {
  console.log('ОТВЕТ ОТ API:', newValue);
});
</script>
