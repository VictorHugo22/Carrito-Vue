<template>
    <section class="d-flex justify-content-between align-items-center mb-4">
        <!-- 
        d-flex: convierte 'section' en un contenedor flexible, hace que los elementos hijos se acomoden en una misma linea horizontal
        justify-content-between: distribuye los elementos con espacios entre ellos
        align-items-center: alinea verticalmente los elementos al centro
        mb-4: margin-botton nivel 4, margen inferior
        -->
        <div>
            <div>
                <h2 class="fw-semibold mb-1">
                    <!-- 
                    fw-semibold: hace que el texto tenga un grosor intermedio
                    mb-1: margin-button
                    -->
                    Productos
                </h2>

                <p class="text-muted mb-0">
                    <!-- 
                    text-muted: hace que el texto se vea mas suave (gris)
                    -->
                    Explora productos disponibles para agregar al carrito.
                </p>
            </div>
        </div>

        <div v-if="cargando" class="alert alert-info">
            <!-- 
            alert: es una clase de Bootstrap para mensajes destacados, 
            alert-info: le da estilo informativo, normalmente azul claro
            -->
            Cargando productos.
        </div>

        <div v-else-if="error" class="alert alert-danger">
            <!-- 
            alert alert-danger: le da estilo de error, normalmente rojo
            -->
            Ocurrio un error al cargar los productos.
        </div>

        <div v-else>
            <ProductGrid :products="productos" />
            <!-- Componente hijo, Manda la variable productos como prop llamada products. -->
        </div>

        <button class="btn btn-success" @click="cargarProductos">
            <!-- btn btn-success: btn es la clase base para que un boton tenga estilo Bootstrap
             btn-success: le da un estilo verde -->
            Recargar
        </button>
    </section>
</template>


<script>
import { obtenerProductos } from '@/services/productService';
import ProductGrid from '@/components/products/ProductGrid.vue';

export default{
    components: {
        ProductGrid
    },

    data() {
        return {
            productos: [],
            cargando: false,
            error: false
        }
    },

    mounted() {
        this.cargarProductos()
    },

    methods: {
        async cargarProductos() {
            try{
                this.cargando = true
                this.error = false

                const productos = await obtenerProductos();

                this.productos = productos
            } catch (error) {
                console.error(error)
                this.error = true
            } finally {
                this.cargando = false
            }
        }
    }
}

</script>