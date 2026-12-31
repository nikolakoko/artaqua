<script setup lang="ts">
import ProductCategoryImage from '~/components/products/ProductCategoryImage.vue'
import BaseButton from '~/components/ui/BaseButton.vue'
import SectionTitle from '~/components/ui/SectionTitle.vue'

type ProductCategory = {
  id: unknown
  title: unknown
}

const placement: Record<string, string> = {
  'bath-shower-trays-hydromassage': 'col-span-2 md:col-span-5 md:row-span-2',
  'shower-enclosures': 'md:col-span-3 md:row-span-2',
  'sanitary-ware': 'md:col-span-3 md:col-start-6 md:row-start-3',
  'bathroom-furniture': 'col-span-2 md:col-span-4 md:col-start-9 md:row-span-2 md:row-start-2',
  'taps-showers': 'md:col-span-5 md:col-start-1 md:row-start-3',
  'accessories': 'md:col-span-4 md:col-start-9 md:row-start-1'
}

const { t, tm } = useI18n()
const { resolveMessage } = useI18nResolved()
const localePath = useLocalePath()

const categories = computed(() => (tm('products.categories') as ProductCategory[]).map(category => ({
  id: resolveMessage(category.id),
  title: resolveMessage(category.title)
})))
</script>

<template>
  <section class="bg-stone-50 py-16 sm:py-20">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col gap-6 lg:flex-row lg:items-end lg:justify-between">
        <SectionTitle
          :eyebrow="t('home.productPreview.eyebrow')"
          :title="t('home.productPreview.title')"
          :description="t('home.productPreview.description')"
        />
        <BaseButton
          :to="localePath('/products')"
          variant="secondary"
        >
          {{ t('home.productPreview.action') }}
        </BaseButton>
      </div>

      <div class="mt-8 grid auto-rows-[clamp(10.5rem,52vw,20rem)] grid-cols-2 gap-2.5 md:auto-rows-[clamp(8.5rem,16vw,12.5rem)] md:grid-cols-12 md:gap-4">
        <div
          v-for="category in categories"
          :key="category.id"
          class="group min-w-0 overflow-hidden rounded-lg"
          :class="placement[category.id]"
        >
          <div class="relative size-full motion-safe:transition-transform motion-safe:duration-500 motion-safe:group-hover:scale-[1.03]">
            <ProductCategoryImage
              :category-id="category.id"
              :alt="category.title"
              preview
            />
            <span
              v-if="category.id === 'taps-showers'"
              class="tap-finishes absolute inset-0 hidden md:block"
              aria-hidden="true"
            />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.tap-finishes {
  background:
    url('/images/products/taps-showers/baterija-za-mijalnik-crna.png') left center / 54% auto no-repeat,
    url('/images/products/taps-showers/baterija-za-mijalnik-zlatna.png') right center / 54% auto no-repeat;
}
</style>
