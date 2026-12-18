<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// PUSHEEN: imágenes remotas según el día y la hora.
const pusheenImages = {
  morning: [
    'https://media1.tenor.com/m/nUu1jPeHrK8AAAAd/pusheen-pusheen-cat.gif',
    'https://media.giphy.com/media/AGRigSDCyGMa4/giphy.gif'
  ],
  afternoon: [
    'https://media.giphy.com/media/lT2s6xXgDx4lO/giphy.gif',
    'https://media.giphy.com/media/jEyKIvmt0BgLC/giphy.gif'
  ],
  evening: [
    'https://media.giphy.com/media/czDldGswQ1beU/giphy.gif',
    'https://media.giphy.com/media/Dbon6L6Dnoa08/giphy.gif'
  ],
  night: [
    'https://media.giphy.com/media/nKdTwjNLfUNpu/giphy.gif',
    'https://media.giphy.com/media/XoTLvspcHWzfO/giphy.gif'
  ]
}

const currentDateTime = ref(new Date())

const pusheenGif = computed(() => {
  const now = currentDateTime.value
  const hour = now.getHours()
  let period = 'morning'

  if (hour >= 12 && hour < 18) period = 'afternoon'
  else if (hour >= 18 && hour < 22) period = 'evening'
  else if (hour >= 22 || hour < 6) period = 'night'

  const dayNumber = Math.floor(
    new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime() / 86400000
  )

  const images = pusheenImages[period]
  const imageIndex = (dayNumber + Math.floor(hour / 6)) % images.length

  return images[imageIndex]
})

const currentSection = ref('home')
const entered = ref(false)
const mobileMenu = ref(false)
const today = new Date()

const sections = [
  { id: 'home', label: 'Inicio', icon: 'bi bi-house-heart' },
  { id: 'phrases', label: 'Frases bonitas', icon: 'bi bi-chat-heart' },
  { id: 'games', label: 'Jueguitos', icon: 'bi bi-controller' },
  { id: 'questions', label: 'Preguntas', icon: 'bi bi-envelope-heart' },
  { id: 'dictionary', label: 'Diccionario', icon: 'bi bi-book-heart' },
  { id: 'music', label: 'Nuestra música', icon: 'bi bi-music-note-beamed' },
  { id: 'calendar', label: 'Calendario', icon: 'bi bi-calendar-heart' },
  { id: 'notes', label: 'Notas especiales', icon: 'bi bi-journal-heart' }
]

const welcomeMessages = [
  'Espero que hoy encuentres muchas razones para sonreír.',
  'Este pequeño rincón siempre tendrá algo bonito para ti.',
  'Que nunca te falten motivos para sentirte querida.',
  'Hoy también mereces cosas bonitas, tranquilidad y mucho amor.',
  'Recuerda que eres una persona increíble y muy especial.'
]

const dailyMessage = computed(() => {
  const index = (today.getFullYear() + today.getMonth() + today.getDate()) % welcomeMessages.length
  return welcomeMessages[index]
})

const streak = ref(1)

function updateStreak() {
  const todayKey = new Date().toDateString()
  const previous = localStorage.getItem('jw_last_visit')
  const savedStreak = Number(localStorage.getItem('jw_streak') || 0)

  if (previous === todayKey) {
    streak.value = Math.max(savedStreak, 1)
    return
  }

  const yesterday = new Date()
  yesterday.setDate(yesterday.getDate() - 1)

  if (previous === yesterday.toDateString()) {
    streak.value = savedStreak + 1
  } else {
    streak.value = 1
  }

  localStorage.setItem('jw_last_visit', todayKey)
  localStorage.setItem('jw_streak', String(streak.value))
}

let clockInterval

onMounted(() => {
  updateStreak()

  clockInterval = window.setInterval(() => {
    currentDateTime.value = new Date()
  }, 60000)

  let favicon = document.querySelector("link[rel~='icon']")

  if (!favicon) {
    favicon = document.createElement('link')
    favicon.rel = 'icon'
    document.head.appendChild(favicon)
  }

  favicon.href = 'https://api.iconify.design/mdi/heart-multiple.svg?color=%23d78eac'
  document.title = "Jacqueline's World ♡"
})

onBeforeUnmount(() => {
  window.clearInterval(clockInterval)
})

function openSection(id) {
  currentSection.value = id
  mobileMenu.value = false
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function enterPage() {
  entered.value = true
  currentSection.value = 'home'
  playSong(songs[0])
}

// FRASES
const phrases = [
  'Tu sonrisa tiene una manera muy bonita de mejorar cualquier día.',
  'Si pudiera guardar momentos, guardaría todos aquellos en los que te veo feliz.',
  'Eres una de esas casualidades que se convierten en algo maravilloso.',
  'Ojalá pudieras verte con mis ojos para entender lo especial que eres.',
  'No necesitas hacer nada extraordinario para ser increíble.',
  'Me gusta tu manera de ser, incluso en esos pequeños detalles que quizás no notas.',
  'Que la vida te devuelva multiplicado todo lo bonito que das.',
  'Hay personas que hacen más bonito el mundo con simplemente existir. Tú eres una.',
  'Tu felicidad también es una de las cosas que más deseo cuidar.',
  'Nunca dudes de lo mucho que vales.',
  'Me encanta que seas tú, sin tener que parecerte a nadie.',
  'Si hoy fue un día difícil, recuerda que mañana puede ser más bonito.',
  'Eres mi pensamiento bonito favorito.',
  'Qué suerte coincidir con alguien como tú.',
  'No hay que esperar una ocasión especial para recordarte lo maravillosa que eres.',
  'Tu forma de ver el mundo tiene algo que me encanta.',
  'Mereces amor del bonito, paciencia y tranquilidad.',
  'Hay detalles pequeños que se quedan en el corazón. Tú eres uno de ellos.',
  'Me gusta imaginar todas las cosas bonitas que todavía nos esperan.',
  'Que nunca se te olvide lo valiosa que eres.',
  'Tu presencia convierte momentos sencillos en recuerdos especiales.',
  'Incluso los días grises tienen algo de luz cuando pienso en ti.',
  'Eres una historia que me gusta seguir leyendo.',
  'Nunca dejes de ser esa persona tan única que eres.'
]

const phraseIndex = ref(0)
const currentPhrase = computed(() => phrases[phraseIndex.value])

function nextPhrase() {
  phraseIndex.value = (phraseIndex.value + 1) % phrases.length
}

// PREGUNTAS
const questions = [
  '¿Qué pequeño detalle puede alegrarte un día?',
  '¿Cuál sería tu viaje soñado?',
  '¿Qué canción podrías escuchar muchas veces?',
  '¿Qué comida nunca te cansa?',
  '¿Qué recuerdo te hace sonreír?',
  '¿Qué lugar te transmite tranquilidad?',
  '¿Qué habilidad te gustaría aprender?',
  '¿Qué película podrías volver a ver?',
  '¿Qué es algo que siempre has querido hacer?',
  '¿Qué color representa tu estado de ánimo?',
  '¿Qué animal te gustaría tener?',
  '¿Cuál sería tu día perfecto?',
  '¿Qué cosa sencilla te hace feliz?',
  '¿Qué libro o historia recomendarías?',
  '¿Qué te gustaría conseguir este año?',
  '¿Qué superpoder escogerías?',
  '¿Qué momento te gustaría repetir?',
  '¿Qué te gustaría aprender de otra cultura?',
  '¿Qué canción describe tu personalidad?',
  '¿Qué significa para ti un día bonito?',
  '¿Qué lugar te gustaría conocer conmigo?',
  '¿Qué tradición te gustaría crear?',
  '¿Qué te ayuda cuando estás triste?',
  '¿Qué es algo que te gustaría intentar sin miedo?',
  '¿Qué detalle nunca olvidarías?',
  '¿Qué sueño te emociona cumplir?',
  '¿Qué te hace sentir orgullosa de ti?',
  '¿Qué harías en una tarde sin obligaciones?',
  '¿Qué recuerdo de tu infancia te gusta?',
  '¿Qué te gustaría que nunca cambiara?'
]

const questionIndex = ref(0)
const currentQuestion = computed(() => questions[questionIndex.value])

function nextQuestion() {
  questionIndex.value = (questionIndex.value + 1) % questions.length
}

// JUEGOS
const compliments = [
  'Tienes una sonrisa que merece aparecer en todas las fotografías.',
  'Eres más fuerte de lo que a veces crees.',
  'Tu manera de ser es una de tus cosas más bonitas.',
  'Tienes un corazón que merece recibir cosas hermosas.',
  'Eres inteligente, valiosa y capaz de lograr muchísimo.',
  'Tu presencia hace que los momentos sean especiales.',
  'No necesitas ser perfecta para ser maravillosa.',
  'Tienes una luz que no deberías permitir que nadie apague.'
]

const compliment = ref('Presiona el botón para descubrir algo bonito.')

function generateCompliment() {
  const index = Math.floor(Math.random() * compliments.length)
  compliment.value = compliments[index]
}

const choices = [
  'Una tarde de películas y abrazos.',
  'Un paseo sin rumbo y muchas fotografías.',
  'Una cena bonita con música tranquila.',
  'Una aventura improvisada.',
  'Una tarde de juegos y risas.',
  'Un día completo sin preocupaciones.'
]

const selectedChoice = ref('Escoge una opción y descubre tu plan.')

function choosePlan() {
  selectedChoice.value = choices[Math.floor(Math.random() * choices.length)]
}

// DICCIONARIO
const dictionary = [
  { word: 'Serendipia', meaning: 'Encontrar algo bonito cuando no estabas buscándolo.' },
  { word: 'Resiliencia', meaning: 'La capacidad de levantarte y seguir adelante.' },
  { word: 'Efímero', meaning: 'Algo que dura poco, pero puede dejar recuerdos enormes.' },
  { word: 'Melifluo', meaning: 'Algo que suena dulce, suave y agradable.' },
  { word: 'Petrichor', meaning: 'El olor tan particular que aparece después de la lluvia.' },
  { word: 'Inefable', meaning: 'Algo tan especial que resulta difícil explicarlo con palabras.' },
  { word: 'Aurora', meaning: 'La luz que anuncia el comienzo de un nuevo día.' },
  { word: 'Sonder', meaning: 'Comprender que cada persona tiene una historia tan compleja como la tuya.' },
  { word: 'Eudaimonía', meaning: 'Una idea de felicidad relacionada con vivir plenamente.' },
  { word: 'Ataraxia', meaning: 'Un estado de tranquilidad y serenidad interior.' },
  { word: 'Limerencia', meaning: 'Un estado de enamoramiento intenso.' },
  { word: 'Etéreo', meaning: 'Algo delicado, ligero y casi irreal.' },
  { word: 'Nostalgia', meaning: 'Una emoción que aparece al recordar algo querido.' },
  { word: 'Afecto', meaning: 'Cariño y aprecio hacia alguien.' },
  { word: 'Gratitud', meaning: 'Reconocer y valorar las cosas buenas que recibimos.' },
  { word: 'Sosiego', meaning: 'Calma, paz y ausencia de preocupaciones.' },
  { word: 'Benevolencia', meaning: 'La intención de hacer el bien a los demás.' },
  { word: 'Anhelo', meaning: 'Un deseo profundo de conseguir o vivir algo.' }
]

const dictionaryIndex = ref(0)
const currentWord = computed(() => dictionary[dictionaryIndex.value])

function nextWord() {
  dictionaryIndex.value = (dictionaryIndex.value + 1) % dictionary.length
}

// MÚSICA
const songs = [
  {
    title: 'Birch Tree',
    artist: 'Strawberry Guy',
    description: 'Una canción para escuchar con calma.',
    video: 'JAl3APTekdg',
    link: 'https://www.youtube.com/watch?v=JAl3APTekdg',
    cover: 'https://placehold.co/600x400/F8DCE8/9B6B82?text=Birch+Tree'
  },
  {
    title: 'Moral of the Story',
    artist: 'Ashe',
    description: 'Una canción con una historia que contar.',
    video: 'VLRVasfC_gc',
    link: 'https://www.youtube.com/watch?v=VLRVasfC_gc',
    cover: 'https://placehold.co/600x400/EBDDF7/80658F?text=Moral+of+the+Story'
  },
  {
    title: '505',
    artist: 'Arctic Monkeys',
    description: 'Para esos momentos de música y pensamientos.',
    video: 'qU9mHegkTc4',
    link: 'https://www.youtube.com/watch?v=qU9mHegkTc4',
    cover: 'https://placehold.co/600x400/DCE8F5/667D9C?text=505'
  }
]

const selectedSong = ref(null)
const selectedSongIndex = ref(0)
const isPlaying = ref(false)
const musicFrame = ref(null)

function playSong(song) {
  const songIndex = songs.findIndex(item => item.title === song.title)
  selectedSongIndex.value = songIndex >= 0 ? songIndex : 0
  selectedSong.value = songs[selectedSongIndex.value]
  isPlaying.value = true
}

function toggleMusic() {
  if (!selectedSong.value) return

  isPlaying.value = !isPlaying.value

  musicFrame.value?.contentWindow?.postMessage(
    JSON.stringify({
      event: 'command',
      func: isPlaying.value ? 'playVideo' : 'pauseVideo',
      args: []
    }),
    '*'
  )
}

function nextSong() {
  selectedSongIndex.value = (selectedSongIndex.value + 1) % songs.length
  playSong(songs[selectedSongIndex.value])
}

// CALENDARIO
const calendarDate = ref(new Date(today.getFullYear(), today.getMonth(), 1))
const selectedDate = ref(new Date())

const monthNames = [
  'Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio',
  'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'
]

const dayNames = ['Dom', 'Lun', 'Mar', 'Mié', 'Jue', 'Vie', 'Sáb']

const calendarTitle = computed(() => {
  return `${monthNames[calendarDate.value.getMonth()]} ${calendarDate.value.getFullYear()}`
})

const calendarCells = computed(() => {
  const year = calendarDate.value.getFullYear()
  const month = calendarDate.value.getMonth()
  const firstDay = new Date(year, month, 1).getDay()
  const totalDays = new Date(year, month + 1, 0).getDate()

  return [
    ...Array(firstDay).fill(null),
    ...Array.from({ length: totalDays }, (_, i) => i + 1)
  ]
})

const romanticMessages = [
  'Que hoy recibas todo el cariño que mereces.',
  'Nunca olvides que tu existencia hace más bonito este mundo.',
  'Te deseo un día lleno de tranquilidad y sonrisas.',
  'Ojalá hoy encuentres algo que te haga muy feliz.',
  'Eres una persona especial y mereces cosas maravillosas.',
  'Que la vida te sorprenda con momentos inolvidables.'
]

const motivationMessages = [
  'No tienes que resolverlo todo hoy. Un paso a la vez.',
  'Confía en tu capacidad, has llegado más lejos de lo que imaginas.',
  'Descansar también es avanzar. No te exijas demasiado.',
  'Tus sueños merecen paciencia y esfuerzo.',
  'No te compares: tu camino tiene su propio ritmo.',
  'Incluso los días difíciles forman parte de tu crecimiento.'
]

const apologyMessages = [
  'Si alguna vez mis palabras te hicieron sentir mal, lo lamento. Quiero aprender a escucharte mejor.',
  'No siempre voy a tener la respuesta correcta, pero sí quiero tener la disposición de entenderte.',
  'Perdón por los momentos en los que no supe expresarme. Quiero mejorar.',
  'Tus sentimientos importan. Nunca quiero que sientas que no tienes espacio para expresarlos.',
  'Reconocer un error también es una forma de cuidar lo que queremos.'
]

const selectedCalendarMessage = computed(() => {
  const date = selectedDate.value
  const index = (date.getDate() + date.getMonth()) % 6

  if (date.getDate() % 3 === 0) return apologyMessages[index % apologyMessages.length]
  if (date.getDate() % 3 === 1) return romanticMessages[index % romanticMessages.length]
  return motivationMessages[index % motivationMessages.length]
})

function chooseDay(day) {
  if (!day) return
  selectedDate.value = new Date(
    calendarDate.value.getFullYear(),
    calendarDate.value.getMonth(),
    day
  )
}

function changeMonth(amount) {
  calendarDate.value = new Date(
    calendarDate.value.getFullYear(),
    calendarDate.value.getMonth() + amount,
    1
  )
}

function isSelectedDay(day) {
  return day &&
    selectedDate.value.getDate() === day &&
    selectedDate.value.getMonth() === calendarDate.value.getMonth() &&
    selectedDate.value.getFullYear() === calendarDate.value.getFullYear()
}

// NOTAS
const defaultNotes = [
  'Espero que nunca te falten razones para sonreír.',
  'No tienes que tener un día perfecto para merecer cariño.',
  'Estoy orgulloso de todo lo que te esfuerzas por conseguir.',
  'Recuerda descansar, tomar agua y tratarte con cariño.',
  'Siempre hay algo bonito esperando por ti.'
]

const notes = ref(JSON.parse(localStorage.getItem('jw_notes') || 'null') || [...defaultNotes])
const newNote = ref('')

function saveNote() {
  const cleanNote = newNote.value.trim()
  if (!cleanNote) return

  notes.value.unshift(cleanNote)
  localStorage.setItem('jw_notes', JSON.stringify(notes.value))
  newNote.value = ''
}

function deleteNote(index) {
  notes.value.splice(index, 1)
  localStorage.setItem('jw_notes', JSON.stringify(notes.value))
}

const formattedToday = computed(() => {
  return new Intl.DateTimeFormat('es', {
    weekday: 'long',
    day: 'numeric',
    month: 'long',
    year: 'numeric'
  }).format(today)
})
</script>
<template>
  <div class="app-shell">
    <!-- BIENVENIDA -->
    <section v-if="!entered" class="welcome-screen">
      <div class="welcome-card">
        <span class="eyebrow">UN LUGAR HECHO CON CARIÑO</span>
        <img :src="pusheenGif" alt="Pusheen" class="welcome-cat">
        <p class="small-label">BIENVENIDA A</p>
        <h1>Jacqueline’s <span>World</span></h1>
        <p class="welcome-description">
          Un pequeño universo de palabras bonitas, música,
          juegos y recuerdos para ti.
        </p>
        <div class="welcome-message">{{ dailyMessage }}</div>
        <button class="primary-button" @click="enterPage">
          Entrar a mi mundo <span>♡</span>
        </button>
        <p class="welcome-footer">Hecho con mucho cariño ✿</p>
      </div>
      <div class="floating-heart heart-one">♡</div>
      <div class="floating-heart heart-two">♡</div>
      <div class="floating-heart heart-three">✿</div>
    </section>

    <!-- APLICACIÓN -->
    <div v-else class="main-layout">
      <div
        v-if="mobileMenu"
        class="mobile-backdrop"
        @click="mobileMenu = false"
      ></div>

      <!-- REPRODUCTOR PERSISTENTE -->
      <div v-if="selectedSong" class="music-dock">
        <div class="dock-song-info">
          <i class="bi bi-music-note-beamed" aria-hidden="true"></i>
          <div>
            <strong>{{ selectedSong.title }}</strong>
            <small>{{ selectedSong.artist }}</small>
          </div>
        </div>

        <div class="dock-video">
          <iframe
            :key="selectedSong.video"
            ref="musicFrame"
            :src="`https://www.youtube-nocookie.com/embed/${selectedSong.video}?autoplay=1&controls=1&rel=0&playsinline=1&enablejsapi=1`"
            title="Reproductor musical de Jacqueline's World"
            allow="autoplay; encrypted-media; picture-in-picture"
            allowfullscreen
          ></iframe>
        </div>

        <div class="dock-controls">
          <button
            @click="toggleMusic"
            :aria-label="isPlaying ? 'Pausar música' : 'Reanudar música'"
          >
            <i :class="isPlaying ? 'bi bi-pause-fill' : 'bi bi-play-fill'"></i>
          </button>
          <button @click="nextSong" aria-label="Siguiente canción">
            <i class="bi bi-skip-forward-fill"></i>
          </button>
        </div>
      </div>

      <aside class="sidebar" :class="{ 'sidebar-open': mobileMenu }">
        <div class="brand">
          <div class="brand-image">
            <img :src="pusheenGif" alt="Pusheen">
          </div>
          <div>
            <h2>Jacqueline’s</h2>
            <span>little world ♡</span>
          </div>
          <button class="close-menu" @click="mobileMenu = false">×</button>
        </div>

        <div class="sidebar-label">TU ESPACIO</div>

        <nav class="navigation">
          <button
            v-for="item in sections"
            :key="item.id"
            :class="{ active: currentSection === item.id }"
            @click="openSection(item.id)"
          >
            <i :class="['nav-icon', item.icon]" aria-hidden="true"></i>
            <span>{{ item.label }}</span>
            <span
              v-if="currentSection === item.id"
              class="active-dot"
            ></span>
          </button>
        </nav>

        <div class="sidebar-bottom">
          <img :src="pusheenGif" alt="Pusheen decorativo">
          <p>Un rinconcito para sonreír.</p>
          <span>Made with ♡</span>
        </div>
      </aside>

      <main class="content-area">
        <header class="topbar">
          <button class="menu-button" @click="mobileMenu = true">☰</button>
          <div class="breadcrumb">
            Jacqueline’s World
            <span>/</span>
            {{ sections.find(s => s.id === currentSection)?.label }}
          </div>
          <div class="topbar-right">
            <span class="online-dot"></span>
            <span>Un día bonito para ti</span>
          </div>
        </header>

        <!-- INICIO -->
        <section v-if="currentSection === 'home'" class="page-section">
          <div class="hero-card">
            <div class="hero-copy">
              <span class="eyebrow">✿ UN ESPACIO ESPECIAL</span>
              <h1>Hola, Jacqueline <span>♡</span></h1>
              <p>
                Qué bonito que estés aquí. Este pequeño mundo tiene
                muchas cositas preparadas para sacarte una sonrisa.
              </p>
              <div class="hero-date">{{ formattedToday }}</div>
              <button class="primary-button" @click="openSection('phrases')">
                Leer algo bonito <span>♡</span>
              </button>
            </div>

            <div class="hero-art">
              <div class="art-circle"></div>
              <img :src="pusheenGif" alt="Pusheen saludando">
              <span class="art-heart">♡</span>
              <span class="art-star">✦</span>
            </div>
          </div>

          <div class="section-heading">
            <div>
              <span class="eyebrow">PARA TI</span>
              <h2>Un poquito de felicidad</h2>
            </div>
            <span class="heading-decoration">✿ ♡ ✿</span>
          </div>

          <div class="daily-card">
            <div class="daily-icon">☀</div>
            <div>
              <span class="card-kicker">TU MENSAJE DEL DÍA</span>
              <h3>{{ dailyMessage }}</h3>
              <p>Que esta frase te acompañe durante el día.</p>
            </div>
            <img :src="pusheenGif" alt="Pusheen">
          </div>

          <div class="stats-grid">
            <article class="stat-card">
              <span class="stat-icon pink">♡</span>
              <div>
                <strong>{{ phrases.length }}</strong>
                <span>Frases bonitas</span>
              </div>
            </article>

            <article class="stat-card">
              <span class="stat-icon purple">✉</span>
              <div>
                <strong>{{ questions.length }}</strong>
                <span>Preguntas para conversar</span>
              </div>
            </article>

            <article class="stat-card">
              <span class="stat-icon peach">♫</span>
              <div>
                <strong>{{ songs.length }}</strong>
                <span>Canciones especiales</span>
              </div>
            </article>

            <article class="stat-card">
              <span class="stat-icon yellow">🔥</span>
              <div>
                <strong>{{ streak }}</strong>
                <span>Días de visita seguidos</span>
              </div>
            </article>
          </div>

          <div class="section-heading">
            <div>
              <span class="eyebrow">EXPLORA</span>
              <h2>¿Qué hacemos hoy?</h2>
            </div>
          </div>

          <div class="shortcut-grid">
            <button class="shortcut-card" @click="openSection('games')">
              <span>🎀</span>
              <strong>Jueguitos</strong>
              <small>Un ratito para divertirse</small>
            </button>

            <button class="shortcut-card" @click="openSection('questions')">
              <span>💭</span>
              <strong>Preguntas</strong>
              <small>Para conocernos un poquito más</small>
            </button>

            <button class="shortcut-card" @click="openSection('music')">
              <span>🎧</span>
              <strong>Música</strong>
              <small>Canciones para escuchar</small>
            </button>

            <button class="shortcut-card" @click="openSection('calendar')">
              <span>🌷</span>
              <strong>Calendario</strong>
              <small>Un mensaje para cada día</small>
            </button>
          </div>

          <div class="home-bottom">
            <img :src="pusheenGif" alt="Pusheen">
            <div>
              <h3>Un recordatorio para ti</h3>
              <p>
                No tienes que hacer grandes cosas para merecer un día bonito.
                A veces, descansar y sonreír ya es suficiente.
              </p>
            </div>
          </div>
        </section>

        <!-- FRASES -->
        <section v-else-if="currentSection === 'phrases'" class="page-section">
          <div class="page-intro">
            <span class="eyebrow">PALABRAS QUE ABRAZAN</span>
            <h1>Unas palabras <span>para ti</span></h1>
            <p>Porque nunca está de más recordar lo especial que eres.</p>
          </div>

          <div class="phrase-feature">
            <span class="quote-mark">“</span>
            <img :src="pusheenGif" alt="Pusheen con cariño">
            <p>{{ currentPhrase }}</p>
            <span class="phrase-caption">Una frase para Jacqueline ♡</span>
            <button class="primary-button" @click="nextPhrase">
              Otra frase bonita ↗
            </button>
          </div>

          <div class="section-heading">
            <div>
              <span class="eyebrow">PEQUEÑOS RECORDATORIOS</span>
              <h2>Guarda estas palabras</h2>
            </div>
          </div>

          <div class="phrase-grid">
            <article
              v-for="(phrase, index) in phrases"
              :key="index"
              class="phrase-card"
            >
              <span>♡</span>
              <p>{{ phrase }}</p>
              <small>Un pensamiento bonito · {{ index + 1 }}</small>
            </article>
          </div>
        </section>

        <!-- JUEGOS -->
        <section v-else-if="currentSection === 'games'" class="page-section">
          <div class="page-intro">
            <span class="eyebrow">UN POQUITO DE DIVERSIÓN</span>
            <h1>Hora de jugar <span>🎀</span></h1>
            <p>Pequeñas actividades para pasar un rato agradable.</p>
          </div>

          <div class="games-grid">
            <article class="game-card">
              <div class="game-illustration pink-bg">
                <img :src="pusheenGif" alt="Pusheen">
              </div>
              <span class="card-kicker">JUEGO 01</span>
              <h2>Máquina de cumplidos</h2>
              <p>
                Presiona el botón y recibe un recordatorio
                de lo maravillosa que eres.
              </p>
              <div class="game-result">{{ compliment }}</div>
              <button class="primary-button" @click="generateCompliment">
                Dame un cumplido ♡
              </button>
            </article>

            <article class="game-card">
              <div class="game-illustration purple-bg"><span>🎁</span></div>
              <span class="card-kicker">JUEGO 02</span>
              <h2>Plan sorpresa</h2>
              <p>
                ¿Qué podríamos hacer en un día libre?
                Deja que la suerte decida.
              </p>
              <div class="game-result">{{ selectedChoice }}</div>
              <button class="primary-button" @click="choosePlan">
                Elegir un plan ✨
              </button>
            </article>

            <article class="game-card">
              <div class="game-illustration peach-bg"><span>🌷</span></div>
              <span class="card-kicker">JUEGO 03</span>
              <h2>Una elección bonita</h2>
              <p>Escoge algo que te gustaría recibir hoy.</p>
              <div class="choice-buttons">
                <button @click="selectedChoice = 'Un abrazo que dure muchísimo. ♡'">
                  Un abrazo
                </button>
                <button @click="selectedChoice = 'Una tarde tranquila y feliz. ☀'">
                  Un día tranquilo
                </button>
                <button @click="selectedChoice = 'Un montón de palabras bonitas. 💌'">
                  Palabras bonitas
                </button>
              </div>
              <div class="game-result">{{ selectedChoice }}</div>
            </article>
          </div>
        </section>

        <!-- PREGUNTAS -->
        <section v-else-if="currentSection === 'questions'" class="page-section">
          <div class="page-intro">
            <span class="eyebrow">CONVERSEMOS</span>
            <h1>Una pregunta <span>para ti</span></h1>
            <p>
              Preguntas para descubrir gustos, sueños,
              recuerdos y pensamientos.
            </p>
          </div>

          <div class="question-card">
            <div class="question-decoration">?</div>
            <img :src="pusheenGif" alt="Pusheen curioso">
            <span class="card-kicker">
              PREGUNTA {{ questionIndex + 1 }} DE {{ questions.length }}
            </span>
            <h2>{{ currentQuestion }}</h2>
            <p>
              No hay respuestas correctas o incorrectas.
              Solo cuéntame lo que piensas.
            </p>
            <button class="primary-button" @click="nextQuestion">
              Otra pregunta ↗
            </button>
          </div>

          <div class="question-tip">
            <span>💗</span>
            <p>
              Consejito: pueden responder la misma pregunta
              y descubrir cuánto tienen en común.
            </p>
          </div>
        </section>

        <!-- DICCIONARIO -->
        <section v-else-if="currentSection === 'dictionary'" class="page-section">
          <div class="page-intro">
            <span class="eyebrow">UNA PALABRA NUEVA</span>
            <h1>Diccionario <span>bonito</span></h1>
            <p>
              Palabras curiosas, significados especiales
              y pequeños descubrimientos.
            </p>
          </div>

          <div class="dictionary-card">
            <div class="dictionary-decoration">A·Z</div>
            <img :src="pusheenGif" alt="Pusheen leyendo">
            <span class="card-kicker">PALABRA {{ dictionaryIndex + 1 }}</span>
            <h2>{{ currentWord.word }}</h2>
            <p>{{ currentWord.meaning }}</p>
            <button class="primary-button" @click="nextWord">
              Descubrir otra palabra ↗
            </button>
          </div>

          <div class="section-heading">
            <div>
              <span class="eyebrow">PEQUEÑO VOCABULARIO</span>
              <h2>Palabras para descubrir</h2>
            </div>
          </div>

          <div class="word-grid">
            <article
              v-for="word in dictionary"
              :key="word.word"
              class="word-card"
            >
              <span>✿</span>
              <h3>{{ word.word }}</h3>
              <p>{{ word.meaning }}</p>
            </article>
          </div>
        </section>

        <!-- MÚSICA -->
        <section v-else-if="currentSection === 'music'" class="page-section">
          <div class="page-intro">
            <span class="eyebrow">SONIDOS Y RECUERDOS</span>
            <h1>Nuestra <span>música</span></h1>
            <p>Tres canciones para acompañar tus momentos favoritos.</p>
          </div>

          <div class="music-layout">
            <div class="song-list">
              <button
                v-for="(song, index) in songs"
                :key="song.title"
                class="song-card"
                :class="{ 'song-active': selectedSongIndex === index }"
                @click="playSong(song)"
              >
                <div class="song-art">
                  <i class="bi bi-music-note-beamed" aria-hidden="true"></i>
                </div>
                <div class="song-info">
                  <strong>{{ song.title }}</strong>
                  <small>{{ song.artist }}</small>
                </div>
                <i
                  :class="selectedSongIndex === index && isPlaying
                    ? 'bi bi-volume-up-fill'
                    : 'bi bi-play-circle'"
                  class="song-play"
                  aria-hidden="true"
                ></i>
              </button>
            </div>

            <div class="music-player">
              <div v-if="selectedSong" class="player-content">
                <div class="player-art">
                  <i class="bi bi-disc" aria-hidden="true"></i>
                </div>
                <span class="card-kicker">NUESTRA COLECCIÓN MUSICAL</span>
                <h2>{{ selectedSong.title }}</h2>
                <p>{{ selectedSong.artist }}</p>
                <p class="player-description">{{ selectedSong.description }}</p>

                <div class="player-controls">
                  <button class="music-control" @click="toggleMusic">
                    <i :class="isPlaying ? 'bi bi-pause-fill' : 'bi bi-play-fill'"></i>
                    {{ isPlaying ? 'Pausar' : 'Reproducir' }}
                  </button>
                  <button class="music-control next-control" @click="nextSong">
                    Siguiente <i class="bi bi-skip-forward-fill"></i>
                  </button>
                </div>

                <span class="song-counter">
                  Canción {{ selectedSongIndex + 1 }} de {{ songs.length }}
                </span>

                <a
                  class="text-link"
                  :href="selectedSong.link"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  Abrir canción en YouTube ↗
                </a>
              </div>

              <div v-else class="empty-player">
                <div class="player-art">
                  <i class="bi bi-music-note-beamed"></i>
                </div>
                <h2>Elige una canción</h2>
                <p>Selecciona una canción de la lista para comenzar.</p>
                <img :src="pusheenGif" alt="Pusheen escuchando música">
              </div>
            </div>
          </div>

          <p class="music-note">
            La música continúa mientras recorres las demás secciones.
            También puedes pausarla o pasar a la siguiente canción
            desde el reproductor flotante.
          </p>
        </section>

        <!-- CALENDARIO -->
        <section v-else-if="currentSection === 'calendar'" class="page-section">
          <div class="page-intro">
            <span class="eyebrow">UN MENSAJE PARA CADA DÍA</span>
            <h1>Calendario <span>de cariño</span></h1>
            <p>Selecciona cualquier fecha para descubrir un mensaje especial.</p>
          </div>

          <div class="calendar-layout">
            <div class="calendar-card">
              <div class="calendar-header">
                <button @click="changeMonth(-1)" aria-label="Mes anterior">‹</button>
                <h2>{{ calendarTitle }}</h2>
                <button @click="changeMonth(1)" aria-label="Mes siguiente">›</button>
              </div>

              <div class="calendar-grid">
                <span
                  v-for="day in dayNames"
                  :key="day"
                  class="weekday"
                >{{ day }}</span>

                <button
                  v-for="(day, index) in calendarCells"
                  :key="index"
                  :disabled="!day"
                  :class="{
                    selected: isSelectedDay(day),
                    'today-cell': day === today.getDate() &&
                      calendarDate.getMonth() === today.getMonth() &&
                      calendarDate.getFullYear() === today.getFullYear()
                  }"
                  @click="chooseDay(day)"
                >{{ day || '' }}</button>
              </div>

              <div class="calendar-legend">
                <span></span>
                Selecciona un día para leer su mensaje
              </div>
            </div>

            <div class="calendar-message">
              <span class="message-flower">🌷</span>
              <span class="card-kicker">TU MENSAJE ESPECIAL</span>
              <h2>
                {{ selectedDate.getDate() }}
                de {{ monthNames[selectedDate.getMonth()] }}
              </h2>
              <p>{{ selectedCalendarMessage }}</p>
              <img :src="pusheenGif" alt="Pusheen con una flor">
            </div>
          </div>
        </section>

        <!-- NOTAS -->
        <section v-else-if="currentSection === 'notes'" class="page-section">
          <div class="page-intro">
            <span class="eyebrow">PEQUEÑOS MENSAJES</span>
            <h1>Una cajita de <span>notas</span></h1>
            <p>Mensajes que puedes guardar y volver a leer cuando quieras.</p>
          </div>

          <div class="note-composer">
            <div class="composer-title">
              <span>💌</span>
              <div>
                <h2>Escribe algo bonito</h2>
                <p>Esta cajita puede guardar tus propios recordatorios.</p>
              </div>
            </div>

            <textarea
              v-model="newNote"
              placeholder="Escribe aquí tu mensaje..."
              rows="4"
            ></textarea>

            <button class="primary-button" @click="saveNote">
              Guardar nota ♡
            </button>
          </div>

          <div class="section-heading">
            <div>
              <span class="eyebrow">TUS MENSAJES</span>
              <h2>Notas guardadas</h2>
            </div>
            <span class="note-count">{{ notes.length }} mensajes</span>
          </div>

          <div v-if="notes.length" class="notes-grid">
            <article
              v-for="(note, index) in notes"
              :key="index"
              class="saved-note"
            >
              <span class="note-heart">♡</span>
              <p>{{ note }}</p>
              <button @click="deleteNote(index)" aria-label="Eliminar nota">
                Eliminar
              </button>
            </article>
          </div>

          <div v-else class="empty-notes">
            Todavía no hay notas. ¡Puedes escribir la primera! ♡
          </div>
        </section>

        <footer class="footer">
          <img :src="pusheenGif" alt="Pusheen">
          <p>Jacqueline’s World</p>
          <span>Un pequeño mundo hecho con cariño ♡</span>
          <small>© 2026 · Para ti, Jacqueline</small>
        </footer>
      </main>
    </div>
  </div>
</template>
