<script setup lang="ts">
import * as z from 'zod'
import type { FormSubmitEvent } from '@nuxt/ui'

const title = 'Contact us'
const description = 'Get in touch with our team. We\'d love to hear from you and will get back to you as soon as possible.'

useSeoMeta({
  title,
  ogTitle: title,
  description,
  ogDescription: description
})

defineOgImage('Saas', { title, description })

const toast = useToast()

const schema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.email('Invalid email'),
  subject: z.string().min(1, 'Subject is required'),
  message: z.string().min(10, 'Message must be at least 10 characters')
})

type Schema = z.output<typeof schema>

const state = reactive<Partial<Schema>>({
  name: undefined,
  email: undefined,
  subject: undefined,
  message: undefined
})

const loading = ref(false)

const details = [{
  icon: 'i-lucide-mail',
  label: 'Email',
  value: 'hello@example.com',
  to: 'mailto:hello@example.com'
}, {
  icon: 'i-lucide-phone',
  label: 'Phone',
  value: '+1 (555) 000-0000',
  to: 'tel:+15550000000'
}, {
  icon: 'i-lucide-map-pin',
  label: 'Office',
  value: '100 Market Street, San Francisco, CA'
}]

async function onSubmit(_event: FormSubmitEvent<Schema>) {
  loading.value = true
  // Simulate a request
  await new Promise(resolve => setTimeout(resolve, 800))
  loading.value = false

  toast.add({
    title: 'Message sent',
    description: 'Thanks for reaching out! We\'ll get back to you shortly.',
    icon: 'i-lucide-check-circle',
    color: 'success'
  })

  state.name = undefined
  state.email = undefined
  state.subject = undefined
  state.message = undefined
}
</script>

<template>
  <div>
    <UPageHero
      :title="title"
      :description="description"
    />

    <UContainer class="pb-24">
      <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-start">
        <div class="flex flex-col gap-8">
          <div class="flex flex-col gap-2">
            <h2 class="text-xl font-semibold text-highlighted">
              Let&apos;s talk
            </h2>
            <p class="text-muted leading-relaxed">
              Have a question, partnership idea, or just want to say hello? Fill out the form
              and our team will be in touch. You can also reach us directly using the details below.
            </p>
          </div>

          <ul class="flex flex-col gap-6">
            <li
              v-for="item in details"
              :key="item.label"
              class="flex items-start gap-4"
            >
              <div class="flex items-center justify-center size-10 rounded-lg bg-elevated shrink-0">
                <UIcon
                  :name="item.icon"
                  class="size-5 text-primary"
                />
              </div>
              <div class="flex flex-col">
                <span class="text-sm text-muted">{{ item.label }}</span>
                <ULink
                  v-if="item.to"
                  :to="item.to"
                  class="font-medium text-highlighted hover:text-primary"
                >
                  {{ item.value }}
                </ULink>
                <span
                  v-else
                  class="font-medium text-highlighted"
                >{{ item.value }}</span>
              </div>
            </li>
          </ul>
        </div>

        <UCard>
          <UForm
            :schema="schema"
            :state="state"
            class="flex flex-col gap-5"
            @submit="onSubmit"
          >
            <div class="grid sm:grid-cols-2 gap-5">
              <UFormField
                label="Name"
                name="name"
                required
              >
                <UInput
                  v-model="state.name"
                  placeholder="Jane Doe"
                  class="w-full"
                />
              </UFormField>

              <UFormField
                label="Email"
                name="email"
                required
              >
                <UInput
                  v-model="state.email"
                  type="email"
                  placeholder="jane@example.com"
                  class="w-full"
                />
              </UFormField>
            </div>

            <UFormField
              label="Subject"
              name="subject"
              required
            >
              <UInput
                v-model="state.subject"
                placeholder="How can we help?"
                class="w-full"
              />
            </UFormField>

            <UFormField
              label="Message"
              name="message"
              required
            >
              <UTextarea
                v-model="state.message"
                :rows="6"
                placeholder="Tell us a bit more..."
                class="w-full"
              />
            </UFormField>

            <UButton
              type="submit"
              label="Send message"
              trailing-icon="i-lucide-send"
              :loading="loading"
              block
            />
          </UForm>
        </UCard>
      </div>
    </UContainer>
  </div>
</template>
