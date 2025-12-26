<script>
import mainSection from "@/components/MainSection.vue";
import CardSection from "@/components/CardSection.vue";
import filterSection from "@/components/filterSection.vue";
import DialogueWindow from "@/components/UIComponents/DialogueWindow.vue";
import MyButton from "@/components/UIComponents/MyButton.vue";


export default {
  components: {
    mainSection, CardSection, filterSection, DialogueWindow, MyButton
  },
  data() {
    return {
      cards: [],
      selectedSort:"none",
      sortOptions:[
        {value:'name', name:'По персонажам'},
        {value:'patronus', name:'По патронусу'},
        {value:'actor', name:'По актерам'},
      ],
      currentSearch: "",
      windowVisible:false,
      login:'',
      password:'',
      username: "",
      surname:"",
      patronymic:"",
      gender:"",
      faculty:[],
      isAuthenticated : false,
      windowAuto: false,
      selectedFaculty: [],
      facultyOptions: [
        {value: 'Gryffindor', name: 'Гриффиндор'},
        {value: 'Slytherin', name: 'Слизерин'},
        {value: 'Ravenclaw', name: 'Когтевран'},
        {value: 'Hufflepuff', name: 'Пуффендуй'}
      ],
      genderOptions: [
          {value: 'male', name: 'Мужской'},
          {value: 'female', name: 'Женский'},
      ],
      selectedGenderOptions:"",
      selectedCharacter: null,
      showCharacterWindow: false,
      favorites:[],
    }
  },
  methods: {
    async fetchData() {
      const res = await fetch("https://hp-api.onrender.com/api/characters");
      this.cards = await res.json();
    },
    receiveFilter() {
      this.selectedSort = "none";
      this.currentSearch = "";
      this.selectedFaculty = [];
      this.selectedGenderOptions = "";
    },
    showWindow() {
      this.windowVisible = true;
    },
    showAuthWindow() {
      this.windowAuto = true;
    },
    userRegistration() {
      let key = Date.now();
      const user = {
        login: this.login,
        password: this.password,
        surname: this.surname,
        gender: this.gender,
        faculty: this.faculty,
        username: this.username,
      }
      sessionStorage.setItem(key.toString(), JSON.stringify(user));
      sessionStorage.setItem('currentUser'.toString(), JSON.stringify(user));
      this.windowVisible = false;

    },
    logout() {
      sessionStorage.removeItem("currentUser");
      this.isAuthenticated = false;
      this.username = "";
    },

    userAuthenticated() {
      let userAuto;
      for(let i=0; i < sessionStorage.length; i++){
        const key = sessionStorage.key(i);
        const value = sessionStorage[key];
        let user = JSON.parse(value);
        if(user.login === this.login && user.password === this.password){
          userAuto = user;
          break;
        }

      }
      if(!userAuto){
        alert('пользователь не найден')
      }

      this.windowAuto = false;
      this.isAuthenticated = true;
      this.username = userAuto.username;
      this.surname = userAuto.surname;

      this.windowAuto = false;
    },
    openCharacterDetails(card) {
      this.selectedCharacter = card;
      this.showCharacterWindow = true;
    },
    toggleFavorite(character) {
      let index = this.favorites.findIndex(fav => fav.name === character.name);
      if (index === -1) {
        this.favorites.push(character);
      } else {
        this.favorites.splice(index, 1);
      }
      if(this.favorites.length > 0){}
    },
    isFavorite(character) {
      return this.favorites.some(fav => fav.name === character.name);
    },

  },
  mounted() {
    this.fetchData();

    const user = sessionStorage.getItem("currentUser");
    if (user) {
      this.isAuthenticated = true;
      this.username = JSON.parse(user).username;
    }
  },

  computed: {
    sortedCard() {
      return this.cards.toSorted((p1,p2)=>p1[this.selectedSort]?.localeCompare(p2[this.selectedSort]))
    },
    filteredByFaculty() {
      if (this.selectedFaculty.length === 0) return this.sortedCard;
      return this.sortedCard.filter(card => this.selectedFaculty.includes(card.house)
      );
    },
    filterByGender() {
      if (!this.selectedGenderOptions) {
        return this.filteredByFaculty;
      }

      return this.filteredByFaculty.filter(card =>
          card.gender &&
          card.gender.toLowerCase() === this.selectedGenderOptions
      );
    }
    ,
    searchCards() {
      return this.filterByGender.filter(hero=>hero.name.toLowerCase().includes(this.currentSearch.toLowerCase()));
    },

  }
}
</script>

<template>
  <main-section>
    <div class="user-greeting">
      <div v-if="isAuthenticated" class="menu">
        <div>
          <span v-if="favorites.length > 0" class="favorites-badge">Количество избранных: {{favorites.length}}</span>
        </div>

        <div class="user-profile">
          <span class="username">{{username +' '+ surname}}</span>
          <my-button @click="logout">Выйти</my-button>
        </div>

      </div>
      <div v-else>
        <my-button class="auth-buttons" @click.submit="showWindow">Регистрация</my-button>
        <my-button class="auth-buttons" @click = 'showAuthWindow'>Авторизация</my-button>
      </div>
    </div>

<!--    окно для регистрации-->
    <dialogue-window v-model:show="windowVisible" class="window">
      <div class="dialog-header">
        <h3 class="window-title">Волшебный вход</h3>
      </div>
      <div class="dialog-body">
        <input type="text" placeholder="Логин" v-model="login">
        <input type="text" placeholder="Пароль" v-model="password">
        <input type="text" placeholder="Фамилия" v-model="surname">
        <input type="text" placeholder="Имя" v-model="username">
        <input type="text" placeholder="Отчество" v-model="patronymic">
        <div class="gender">
          <input type="radio" name="gen" id="m" value="male" v-model="gender"> Мужской
          <input type="radio" name="gen" id="w" value="female" v-model="gender"> Женский
        </div>
        <div class="curse">
          <input type="checkbox" id="griffindor" value="гриффиндор" v-model="faculty">Гриффиндор
          <input type="checkbox" id="slitherine" value="слизерин" v-model="faculty">Слизерин
          <input type="checkbox" id="kogtevran" value="когтевран" v-model="faculty">Когтевран
          <input type="checkbox" id="hufflepuff" value="пуффендуй" v-model="faculty">Пуффендуй
        </div>
      </div>
      <div class="dialog-footer">
        <my-button class="magic-btn" @click="userRegistration">Зарегистрироваться</my-button>
      </div>
    </dialogue-window>

<!--    окно для авторизации-->
    <dialogue-window v-model:show="windowAuto" class="window">
      <div class="dialog-header">
        <h3 class="window-title">Добро пожаловать</h3>
      </div>
      <div class="dialog-body">
        <input type="text" placeholder="Логин" v-model="login">
        <input type="text" placeholder="Пароль" v-model="password">
      </div>
      <div class="dialog-footer">
        <my-button class="magic-btn" @click="userAuthenticated">Войти</my-button>
      </div>
    </dialogue-window>
  </main-section>

<!--  параметры для сортировки-->
  <section class="section-page">
    <div class="container">
      <section class="parametres">
        <div class="container container__parametres">
          <filter-section v-model="selectedSort" :options="sortOptions" class="filt-container"></filter-section>
          <filter-section v-model="selectedFaculty" :options="facultyOptions" class="filt-container"></filter-section>
          <filter-section v-model="selectedGenderOptions" :options="genderOptions" class="filt-container"></filter-section>
          <input placeholder="Search..." v-model="currentSearch" class="input-search">
          <my-button class="receive" @click="receiveFilter">Сбросить параметры</my-button>
        </div>
      </section>
    </div>

    <div class="container" id="section-card">
      <card-section v-bind:cards="searchCards"  @select="openCharacterDetails" :is-favorite="isFavorite" @toggle-favorite="toggleFavorite"/>
    </div>

<!--    диалоговое окно-->
    <dialogue-window v-model:show="showCharacterWindow" class="window-hero">
      <div class="dialog-header">
        <p class="window-title">{{ selectedCharacter.name }}</p>
      </div>
      <div class="dialog-hero-body" v-if="selectedCharacter">
        <img :src="selectedCharacter.image">
        <div class="info-hero">
          <p><strong>Actor:</strong> {{selectedCharacter.actor }}</p>
          <p><strong>Gender:</strong> {{selectedCharacter.gender}}</p>
          <p><strong>House:</strong> {{selectedCharacter.house || 'Неизвестно' }}</p>
          <p><strong>Patronus:</strong> {{selectedCharacter.patronus || 'Неизвестно' }}</p>
          <p><strong>Birthdate:</strong> {{selectedCharacter.dateOfBirth || 'Неизвестно' }}</p>
          <p><strong>Species:</strong> {{selectedCharacter.species }}</p>
          <p><strong>Alternate names:</strong> {{selectedCharacter.alternate_names }}</p>
          <p><strong>Ancestry:</strong> {{selectedCharacter.ancestry }}</p>
          <p><strong>hairColour:</strong> {{selectedCharacter.hairColour }}</p>
          <p><strong>Hogwarts student:</strong> {{selectedCharacter.hogwartsStudent }}</p>
          <p><strong>Alternate actors:</strong> {{selectedCharacter.alternate_actors }}</p>
          <p><strong>Alive:</strong> {{selectedCharacter.alive }}</p>
        </div>

      </div>
    </dialogue-window>
  </section>

</template>

<style scoped>
html {
  scroll-behavior: smooth;
}

.menu {
  width: 1200px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.section-page {
  background-color: #212122;
  background-attachment: fixed;
  background-size: cover;
  background-position: center;
  min-height: 100vh;
  position: relative;
}
.container__parametres {
  width: 100%;
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
}

main-section {
  position: relative;
}
.favorites-badge {
  margin: 0 15px;
  color: white !important;
  font-size: 18px;
}

dialogue-window {
  border: 3px white solid;
}

.username{
  color: white;
  margin-right: 15px;
}

.parametres {
  padding: 10px 0 10px 0;
  position: relative;
  z-index: 1;
  width: 100%;
  display: flex;
  justify-content: space-between;
}

.auth-buttons{
  margin-left: 15px;
}

.dialog-hero-body {
  display: flex;
  padding: 20px;
  background-color: #1a1a1a;
  justify-content: space-between;
  color: white;
}

.dialog-hero-body img {
  width: 50%;
}

.info-hero {
  margin-left: 50px;
}

.user-greeting {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  position: absolute;
  top: 0;
  right: 10%;
  margin-top: 10px;

}

.input-search {
  background-color: inherit;
  border: 1px white solid;
  border-radius: 40px;
  padding:5px;
  width: 40%;
  color: white;
  min-height: 20px;
}

.window {
  border: 1px solid #333;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
}

.dialog-header {
  background-color: #212122;
  color: #f2e3d5;
  padding: 20px;
  border-bottom: 1px solid #333;
}
.favorites-badge {
  margin: 0 15px;
  color: red;
  font-size: 18px;
}

.dialog-body {
  padding: 20px;
  background-color: #1a1a1a;
}

.dialog-footer {
  padding: 15px 20px;
  background-color: #212122;
  border-top: 1px solid #333;
  display: flex;
  justify-content: flex-end;
}

input[type="text"] {
  width: 100%;
  padding: 12px 15px;
  margin: 8px 0;
  border: none;
  border-radius: 0;
  font-size: 16px;
  color: #212122;
  transition: all 0.3s;
  background-color: rgba(255, 255, 255);
}

input[type="text"]:focus {
  outline: none;
  background-color: white;
}

.gender, .curse {
  margin: 20px 0;
  color: #f2e3d5;
}

input[type="radio"],
input[type="checkbox"] {
  margin-right: 10px;
  accent-color: #733232;
}

input[type="text"] {
  width: 100%;
  padding: 12px 15px;
  margin: 8px 0;
  border-radius: 30px;
  font-size: 16px;
  background-color: rgba(255, 255, 255);
  transition: all 0.3s;
}

input[type="text"]:focus {
  outline: none;
}

.window-title {
  font-family: "Bigelow Rules", sans-serif;
  font-size: 2rem;
  text-align: center;
  color: white;
}

</style>





