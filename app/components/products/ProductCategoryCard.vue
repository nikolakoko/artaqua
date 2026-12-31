<script setup lang="ts">
import ProductCategoryImage from '~/components/products/ProductCategoryImage.vue'

type ProductCategory = {
  id: unknown
  title: unknown
  shortDescription: unknown
}

const props = defineProps<{
  category: ProductCategory
  index: number
  galleryCount: number
}>()

const emit = defineEmits<{
  openGallery: [index: number]
}>()

const { t } = useI18n()
const { resolveMessage } = useI18nResolved()

const title = computed(() => resolveMessage(props.category.title))
const descriptionId = useId()
</script>

<template>
  <article
    class="group relative flex h-full min-w-0 flex-col overflow-hidden rounded-lg border border-slate-200 bg-white shadow-sm transition hover:-translate-y-0.5 hover:border-cyan-200 hover:shadow-lg hover:shadow-slate-900/8"
  >
    <ProductCategoryImage
      :category-id="resolveMessage(category.id)"
      :alt="title"
    />

    <div class="flex flex-1 flex-col p-6">
      <h2 class="text-xl font-semibold text-slate-900">
        {{ title }}
      </h2>

      <p
        :id="descriptionId"
        class="mt-3 text-sm leading-6 text-slate-600"
      >
        {{ resolveMessage(category.shortDescription) }}
      </p>

      <div class="mt-auto pt-6">
        <button
          type="button"
          class="inline-flex cursor-pointer items-center gap-2 rounded-full bg-cyan-100 px-4 py-2 text-sm font-semibold text-cyan-900 after:absolute after:inset-0 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-cyan-700"
          :aria-label="t('products.gallery.openGalleryFor', { title })"
          :aria-describedby="descriptionId"
          @click="emit('openGallery', index)"
        >
          <UIcon
            name="i-lucide-images"
            class="size-4"
          />
          {{ t('products.gallery.viewGallery') }}
          <span
            v-if="galleryCount"
            class="text-cyan-700"
          >
            {{ t('products.gallery.imageCount', { count: galleryCount }) }}
          </span>
        </button>
      </div>
    </div>
  </article>
</template>
