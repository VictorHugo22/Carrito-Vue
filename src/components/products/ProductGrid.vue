<template>
    <div class="row">
        <div 
        v-for="product in products"
        :key="product.id"
        class="col-12 col-md-6 col-lg-4 mb-4">
            <ProductCard :product="product" />
        </div>
    </div>
</template> 

<script>
import ProductCard from './ProductCard.vue';

export default {
    components: {
        ProductCard
    },

    props: {
        products: {
            type: Array,
            required: true
        }
    }
}

</script>