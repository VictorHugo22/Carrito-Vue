<template>
    <div class="card h-100">
        <img
        :src="product.thumbnail"
        class="card-image-top"
        :alt="product.tittle"
        >

        <div class="card-body">
            <div class="d-flax justify-content-between align-items-center mb-2">
                <span class="badge text-bg-success">
                    {{ product.category }}
                </span>
                <span class="fw-semiblod">
                    {{ product.price }}
                </span>
            </div>

            <h5 class="card-tittle">
                {{ product.tittle }}
            </h5>

            <p class="card-text text-muted">
                {{ product.description }}
            </p>

            <button class="btn btn-success w-100">
                Agregar al carrito
            </button>

        </div>
    </div>
</template>

<script>
export default{
    props: {
        product: {
            type: Object,
            required: true
        }
    }
}
</script>