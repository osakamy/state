<script setup>
    import { ref } from 'vue'

    const isActive = ref(false)
    const hasError = ref(false)
</script>

<template>
  <div class="main">
    <div class="main__container">
        <div class="main__button">
            <button class="main__button--active" @click="isActive = !isActive">Активировать</button>
            <button class="main__button--error" @click="hasError = !hasError">Показать ошибку</button>
        </div>
        <div class="main__info">
            <p class="main__text" :class="{ active: isActive, 'main__text--style': hasError }" :style="{ backgroundColor: isActive ? 'lightgreen' : hasError ? 'lightcoral' : 'lightgray' }">
                Lorem ipsum, dolor sit amet consectetur adipisicing elit. Numquam rem explicabo asperiores aspernatur. Qui libero ad doloremque corrupti omnis quis sapiente illum veniam ab ipsum, doloribus mollitia deserunt. Dolor, beatae.
            </p>
        </div>
    </div>
   </div>
    
</template>

<style scoped lang="scss">
    .main {
        display: flex;
        height: 100vh;
        text-align: center;
        align-items: center;
        justify-content: center;

        &__button {
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto;
            gap: 40px;
            margin-bottom: 40px;
        }
        
        &__text {
            display: flex;
            justify-content: center;

            &--style {
                color: red;
            }
        }
    }

    .active {
    font-weight: bold;
    color: green;
    }

    .main__button--active {
            padding: 30px;
            cursor: pointer;
        }

    .main__button--error {
            padding: 30px;
            cursor: pointer;
        }
</style>