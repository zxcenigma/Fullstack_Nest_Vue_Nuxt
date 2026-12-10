# Гайд по видосу с ютуба

[Сам гайд](https://www.youtube.com/watch?v=vIeuZIGQPxs)

```bash
npm create nuxt@latest
```

### Если не работает `npm install`

```bash
npm ci --ignore-scripts --verbose
npm run postinstall
npm i -D @nuxt/devtools@^4.3.0
npm run dev
```

**SSR** — Server Side Rendering

## Автозаполнение

`Ctrl+Shift+P` → `Preferences`

```jsonc
// автозакрытие тега
"emmet.triggerExpansionOnTab": true,
"emmet.includeLanguages": {
  "vue": "html",
},
// 2 отступа
"[vue]": {
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.detectIndentation": false
}
```
## Разница Nuxt 2 и Nuxt 4

| Что | Nuxt 2 | Nuxt 4 |
| --- | --- | --- |
| Версия Vue | Vue 2 | Vue 3 |
| Обычный стиль кода | `data`, `methods`, `computed` внутри `export default` | `<script setup>` с `ref`, `computed` и функциями |
| Динамический маршрут | `_id.vue` | `[id].vue` |
| Параметры URL в скрипте | `this.$route.params.id` | `useRoute().params.id` |
| Переход из кода | `this.$router.push('/users')` | `await navigateTo('/users')` |
| Вывод страницы | `<Nuxt />`, для дочерней — `<NuxtChild />` | `<NuxtPage />` |
| Загрузка данных страницы | `asyncData`, хук `fetch` | `useFetch`, `useAsyncData` |

Подробности: [страницы и маршруты](https://nuxt.com/docs/4.x/migration/pages-and-layouts), [загрузка данных](https://github.com/nuxt/nuxt/blob/main/docs/7.migration/7.component-options.md).


<a> - переход между страницами с перезагрузкой
<NuxtLink> - переход между страницами без перезагрузки