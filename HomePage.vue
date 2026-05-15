<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar color="primary">
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
      <h3>Prakiraan Suhu Per Jam</h3>

      <!--Tabel sederhana menggunakan grid-->
      <ion-grid class="weather-table">
        <ion-row class="header-row">
          <ion-col size="7">Waktu (Time)</ion-col>
          <ion-col size="5">Suhu</ion-col>
        </ion-row>

        <ion-row v-for="(time, index) in weatherData.time" :key="index" class="data-row">
          <ion-col size="7">{{ formatTime(time) }}</ion-col>
          <ion-col size="5">
            <strong>{{ weatherData.temp[index] }}&deg;C</strong>
          </ion-col>
        </ion-row>
      </ion-grid>

      <div v-if="weatherData.time.length ===0" class="ion-text-center">
        <p>Memuat data... </p>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonGrid, IonRow, IonCol } from '@ionic/vue';
import { onMounted, reactive } from 'vue';

//state untuk menyimpan data cuaca
const weatherData = reactive({
  time: [] as String[],
  temp: [] as number[]
});

//fungsi ambil data dari API
const fetchWeather = async () => {
  try {
    const url = "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";
    const response = await fetch(url);
    const data = await response.json();

    weatherData.time = data.hourly.time;
    weatherData.temp = data.hourly.temperature_2m;
  } catch (error) {
    console.error ("Gagal mengambil data:", error);
  }
};

//merapikan format waktu agar enak dilihat
const formatTime = (timeSrc: String) => {
  return timeSrc.replace('T', ' ');
};

//jalankan fungsi saat komponen di tempel (load)
onMounted(() => {
  fetchWeather();
});
</script>

<style scoped>
.weather-table{
  border: 1px solid #ddd;
  border-radius: 8px;
  overflow: hidden;
}

.header-row{
  background-color: #f4f5f8;
  font-weight: bold;
  border-bottom: 2px solid #ddd;
}

.data-row {
  border-bottom: 1px solid #eee;
}

.data-row :nth-child(even) {
  background-color: #fafafa;
}
</style>