<script>

import dialogueWindow from "@/components/UIComponents/DialogueWindow.vue";
  export default {
    components: {
      dialogueWindow
    },
    props :{
      cards : {
        type: Array,
        required: true
      },
      isFavorite: {
        type: Function,
        required: true
      }
    },
    methods: {
      handleFavoriteClick(card) {
        this.$emit('toggle-favorite', card);
      }
    }

  }
</script>

<template>
  <div class="card-grid">
    <div class="card-container" v-for="card in cards" @click="$emit('select', card)">
      <div class="card-elem">
          <div class="img-container">
            <img :src="card.image" alt="">
          </div>
        <p class="name-person">{{card.name}}</p>
        <p class="title">Факультет</p>
        <p class="text">{{card.house}}</p>
        <p class="title">Дата рождения</p>
        <p class="text">{{card.dateOfBirth}}</p>
        <p class="title">Патронус</p>
        <p class="text">{{card.patronus}}</p>
        <p class="title">Актер</p>
        <p class="text">{{card.actor}}</p>
        <p class="title">Родословная</p>
        <p class="text">{{card.ancestry}}</p>
        <slot></slot>
        <button @click.stop="handleFavoriteClick(card)" class="heart-icon" :class="{'is-favorite': isFavorite(card)}">🖤</button><span>Добавить в избранное</span>
      </div>
    </div>
  </div>

</template>

<style scoped>
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.card-container {
  border: 1px solid #212125;
  border-radius: 8px;
  padding: 15px;
  transition: transform 0.3s ease;
}

.card-elem {
  color: white;
}
.text {
  font-family: "Bigelow Rules", sans-serif;
  font-size: 1.6rem;
  margin: 5px 0;}
.name-person {
  font-family: "Bigelow Rules", sans-serif;
  font-size: 2.5rem;
  text-align: center;
  margin-bottom: 10px;
}

.title {
  font-weight: bold;
  font-size: 1.4rem;
  margin-top: 10px;
}

.img-container img {
  width: 100%;
  height: 350px;
  object-fit:cover;
  border-radius: 4px;
  margin-bottom: 20px;
  object-position: top;
}
.heart-icon {
  margin-top: 15px;
  background: white;
  color: #212122;
  border: none;
  font-size: 24px;
  padding: 5px;
  border-radius: 50px;
  margin-right: 10px;
  text-align: center;
}
</style>