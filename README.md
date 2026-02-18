# Weather App

Kotlin-pohjainen säätiedotussovellus, joka hakee säätiedot OpenWeatherMap API:sta.

## Teknologiat

### Retrofit
- Hoitaa HTTP-pyyntöjen hallinnan
- Yksinkertaistaa API-kutsujen tekemistä
- Muuntaa JSON-vastaukset automaattisesti Kotlin-olioiksi

### Gson
- JSON-parseri, joka toimii Retrofitin kanssa
- Muuntaa JSON-datan dataluokiksi automaattisesti
- Ei tarvitse manuaalista parseointia

### Coroutines
- API-kutsut suoritetaan taustasäikeessä
- Estää UI:n jäätymisen verkkooperaatioiden aikana
- UI päivittyy automaattisesti kun data on haettu

### Compose UI & ViewModel
- ViewModel hallitsee `WeatherUiState`-tilaoliota
- Compose reagoi tilamuutoksiin automaattisesti
- Deklaratiivinen UI päivittyy kun tila muuttuu

## API-avain

API-avain on tallennettu turvallisesti:
1. `local.properties` → lisätty lokaalimuuttujana
2. `BuildConfig` → generoitu build-aikana
3. `Retrofit` → käytetään API-kutsuissa

**Huom:** `local.properties` ei ole versionhallinnassa (.gitignore)