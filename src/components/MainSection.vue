<script>
export default {}
</script>

<template>
  <section class="hogwarts-section">
      <div class="buttons">
        <slot></slot>
      </div>
      <div class="information-nain">
        <p class="title">Welcome to Hogwarts</p>
        <a class="learn" href="#section-card">Узнать больше</a>
      </div>
  </section>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Bigelow+Rules&family=Nunito:ital,wght@0,200..1000;1,200..1000&display=swap');

.hogwarts-section {
  background-image: url("src/assets/img/backround.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  height: 100vh;
}

.container {
  width: 1200px;
  margin: 0 auto;
}

.information-nain {
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: white;
  position: relative;
  flex-direction: column;
}

.buttons {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  width: 100%;
  position: absolute;
  top: 0;
  right: 0;
  z-index: 100;
}

.title {
  font-family: "Bigelow Rules", sans-serif;
  font-size: 6em;
}

.learn {
  background-color: #733232;
  color: white;
  padding: 10px 15px;
  border: none;
  margin-top: 20px;
  border-radius: 50px;
  transition: .2s;
}

.learn:hover {
  background-color: #eb9c00;
  transition: .3s;
}
</style>