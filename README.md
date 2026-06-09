# smart-home
# 🏠 Inteligentna Stacja Domowa

Projekt inteligentnej stacji monitorującej środowisko zbudowanej na platformie Arduino UNO. System monitoruje warunki otoczenia, wykrywa obiekty w pobliżu oraz reaguje za pomocą sygnalizacji świetlnej, dźwiękowej i mechanicznej.

## 📋 Funkcje

- 🌡️ Pomiar temperatury powietrza
- 💧 Pomiar wilgotności powietrza
- 📏 Pomiar odległości od obiektów
- 💡 Detekcja poziomu oświetlenia
- 📺 Wyświetlanie danych na ekranie LCD 1602
- 🚨 System alarmowy
- 🔴🟢🔵 Sygnalizacja za pomocą diody RGB
- 🔊 Alarm dźwiękowy (buzzer)
- ⚙️ Automatyczna reakcja serwomechanizmu
- 🔘 Reset alarmu przyciskiem

---

## 🛠️ Wykorzystane komponenty

| Komponent | Ilość |
|------------|--------|
| Arduino UNO R3 | 1 |
| LCD 1602 | 1 |
| DHT11 | 1 |
| HC-SR04 | 1 |
| Fotorezystor (LDR) | 1 |
| Dioda RGB | 1 |
| Buzzer aktywny | 1 |
| Serwomechanizm SG90 | 1 |
| Potencjometr | 1 |
| Przycisk | 1 |
| Breadboard | 1 |
| Rezystory | kilka |
| Przewody połączeniowe | wg potrzeb |

---

## 🔌 Schemat połączeń

### LCD 1602

| LCD | Arduino |
|------|---------|
| RS | D7 |
| E | D6 |
| D4 | D5 |
| D5 | D4 |
| D6 | D3 |
| D7 | D2 |

### DHT11

| DHT11 | Arduino |
|--------|---------|
| DATA | D8 |

### HC-SR04

| HC-SR04 | Arduino |
|----------|---------|
| TRIG | D9 |
| ECHO | D10 |

### Buzzer

| Buzzer | Arduino |
|---------|---------|
| + | D12 |

### Serwo SG90

| Servo | Arduino |
|--------|---------|
| Signal | D13 |

### RGB LED

| Kolor | Arduino |
|--------|---------|
| Red | A1 |
| Green | A2 |
| Blue | A3 |

### LDR

| Element | Arduino |
|----------|---------|
| Wyjście dzielnika napięcia | A0 |

### Przycisk

| Przycisk | Arduino |
|-----------|---------|
| Wejście | A4 |

---

## ⚙️ Zasada działania

### Tryb normalny

System cyklicznie:

1. Odczytuje temperaturę i wilgotność z czujnika DHT11.
2. Mierzy odległość za pomocą HC-SR04.
3. Odczytuje poziom oświetlenia z fotorezystora.
4. Wyświetla dane na ekranie LCD.

### Reakcja na światło

- Niski poziom światła → dioda RGB świeci na niebiesko.
- Wysoki poziom światła → dioda RGB świeci na zielono.

### Tryb alarmowy

Jeżeli wykryty obiekt znajduje się bliżej niż **20 cm**:

- uruchamiany jest buzzer,
- dioda RGB zmienia kolor na czerwony,
- serwomechanizm obraca się do pozycji 90°,
- na ekranie LCD wyświetlany jest komunikat alarmowy.

### Reset alarmu

Po naciśnięciu przycisku:

- alarm zostaje wyłączony,
- buzzer przestaje działać,
- serwo wraca do pozycji początkowej,
- system wraca do normalnej pracy.

---

## 📁 Struktura projektu

```text
├── README.md
├── inteligentna_stacja_domowa.ino
├── inteligentna stacja domowa.kicad_sch
└── dokumentacja.pdf
```

---

## 📚 Wymagane biblioteki

Zainstaluj następujące biblioteki w Arduino IDE:

```cpp
LiquidCrystal
DHT sensor library
Adafruit Unified Sensor
Servo
```

---

## 🚀 Uruchomienie

1. Sklonuj repozytorium:

```bash
git clone https://github.com/twoj-login/inteligentna-stacja-domowa.git
```

2. Otwórz plik `.ino` w Arduino IDE.

3. Zainstaluj wymagane biblioteki.

4. Podłącz układ zgodnie ze schematem.

5. Wgraj program do Arduino UNO.

---

## 🔮 Możliwe rozszerzenia

- Integracja z Wi-Fi (ESP8266 / ESP32)
- Powiadomienia na telefon
- Rejestracja danych do pliku CSV
- Panel WWW do monitorowania
- Sterowanie przez aplikację mobilną
- Integracja z Home Assistant

---

## 👨‍💻 Autor

Projekt wykonany w ramach nauki elektroniki i programowania mikrokontrolerów Arduino.

## 📄 Licencja

Projekt udostępniony na licencji MIT.
