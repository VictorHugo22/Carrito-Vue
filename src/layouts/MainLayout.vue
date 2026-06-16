<template>
    <AppHeader />

    <main class="container mt-4">
        <HomeView />
    </main>

    <AppFooter />
</template>


<script>
import AppFooter from '@/components/layout/AppFooter.vue';
import AppHeader from '@/components/layout/AppHeader.vue';
import HomeView from '@/views/HomeView.vue';

export default {
    components: {
        AppHeader,
        AppFooter,
        HomeView
    }
}

</script>