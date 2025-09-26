<template>
  <div class="p-8 bg-gray-900 min-h-screen text-white">
    <NuxtLink to="/posts" class="text-green-400 hover:underline">← Назад к этому дерьму</NuxtLink>

    <div v-if="pending">Загружаю твой высер...</div>

    <div v-else-if="networkError || apiError" class="bg-red-800 p-4 rounded mt-4">
        <h2 class="font-bold text-xl">Пиздец, не могу загрузить пост!</h2>
        <pre class="mt-2">{{ networkError?.message || apiError?.error_msg }}</pre>
    </div>
    
    <!-- 
      Вот, блядь, твоя главная ошибка!
      Обращаемся к ПЕРВОМУ ЭЛЕМЕНТУ МАССИВА `postData.response[0]`
    -->
    <div v-else-if="postData && postData.response && postData.response.length > 0" class="mt-4">
      <h1 class="text-3xl font-bold">Пост #{{ postData.response.id }}</h1>
      <p class="text-gray-400 mt-2">От владельца: {{ postData.response.owner_id }}</p>
      <div class="mt-6 prose prose-invert max-w-none" v-html="postData.response.text.replace(/\n/g, '<br>')"></div>
    </div>

    <div v-else class="text-gray-500 mt-4">
      Пост не найден или API вернуло хуйню.
    </div>
  </div>
</template>

<script setup>
const route = useRoute();
const postId = route.params.id;

const apiUrl = `http://openvk.xyz/method/wall.getById?access_token=24309-8fa3143f-89c65298-7b80ee16-2148811c-114f00d7-064398c7-163b6e2a-b0e36dd7-75582c05-jill&posts=${postId}`;

const { data: postData, pending, error: networkError } = await useFetch(apiUrl, {
  key: `post-${postId}`,
  lazy: true
});

const apiError = computed(() => postData.value?.error);
</script>
