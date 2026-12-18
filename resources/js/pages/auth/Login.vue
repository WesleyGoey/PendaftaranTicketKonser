<script setup lang="ts">
import { onMounted, ref } from 'vue';
import { Form, Head } from '@inertiajs/vue3';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import TextLink from '@/components/TextLink.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Spinner } from '@/components/ui/spinner';
import { register } from '@/routes';
import { store } from '@/routes/login';

defineOptions({
    layout: {
        title: 'Log in to your account',
        description: 'Enter your email and password below to log in',
    },
});

defineProps<{
    status?: string;
}>();

// Pesan hilang sendiri setelah beberapa detik.
const showStatus = ref(true);
onMounted(() => setTimeout(() => (showStatus.value = false), 5000));
</script>

<template>
    <Head title="Log in" />

    <div
        v-if="status && showStatus"
        role="status"
        class="flex items-center justify-between gap-3 rounded-xl border border-emerald-300/40 bg-emerald-300/10 py-1 pr-1 pl-4 text-sm font-medium text-emerald-100"
    >
        <p>{{ status }}</p>
        <button
            type="button"
            aria-label="Close"
            class="grid size-9 shrink-0 cursor-pointer place-items-center rounded-full text-xl leading-none hover:bg-white/10"
            @click="showStatus = false"
        >
            &times;
        </button>
    </div>

    <Form
        v-bind="store.form()"
        :reset-on-success="['password']"
        v-slot="{ errors, processing }"
        class="flex flex-col gap-6"
    >
        <div class="grid gap-6">
            <div class="grid gap-2">
                <Label for="email">Email address</Label>
                <Input
                    id="email"
                    type="email"
                    name="email"
                    required
                    v-focus
                    :tabindex="1"
                    autocomplete="email"
                    placeholder="email@example.com"
                />
                <InputError :message="errors.email" />
            </div>

            <div class="grid gap-2">
                <Label for="password">Password</Label>
                <PasswordInput
                    id="password"
                    name="password"
                    required
                    :tabindex="2"
                    autocomplete="current-password"
                    placeholder="Password"
                />
                <InputError :message="errors.password" />
            </div>

            <Button
                type="submit"
                class="mt-2 h-11 w-full rounded-full font-bold"
                :tabindex="3"
                :disabled="processing"
                data-test="login-button"
            >
                <Spinner v-if="processing" />
                Log in
            </Button>
        </div>

        <div class="text-center text-sm text-muted-foreground">
            Don't have an account?
            <TextLink :href="register()" :tabindex="4">Sign up</TextLink>
        </div>
    </Form>
</template>
