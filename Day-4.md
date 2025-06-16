
---

# 🍹 BarBot Project Wiki

Welcome to the official wiki for **BarBot** – our automated robot drink dispenser! This project brings together hardware prototyping, electronics, and web programming to deliver a drink at the push of a button.

---

## 📦 Prototype Development

We started by visualizing and building a **physical model** for the BarBot. The first prototype was constructed using **cardboard and basic power tools** to outline the functional design and component placement.

![Model of BarBot body](https://lh3.googleusercontent.com/pw/AP1GczNhrL8Uo_JhGUS9gLYqqpOFlVY-NLzk7VOGc17ozOdl8o6TSTdxQmPoud_P0c033wsPEAd1mKvgbJG9WVO3rlNm6exNlLm4Ja61PzkRZChKTMswaCtSrdz9p3YbaZpBjpGHTanFc5Rm5uOdYtPTGUle=w1420-h1894-s-no?authuser=0)

![Finished cardboard prototype](https://lh3.googleusercontent.com/pw/AP1GczNGkkxuwy5O6d1o7-2S2QVPNrbjFAkw6OzNGBLqWuHxVO02bs6JzBgqA884OX-MAIM2g5hAMgQmYQ6NupbMVKLiUsRSR89LcEQmvVhUYQikcb4vcL1XBYi6Dti8KnrD5oxsBHCyOeygPoHIi_9ojWrz=w1420-h1894-s-no?authuser=0)

---

## 🧠 Electronics and Circuit Design

We laid out the circuit connections for the BarBot using an **ESP32** microcontroller, with motors to dispense the drinks. A separate code was written on the **Arduino IDE** to control these motors and interface them with the ESP32.

![Working on the pin layout for components](https://lh3.googleusercontent.com/pw/AP1GczOas5_GTdSf7dxpUyVc7IJimf4ixgM1Ojty6s01JUuP5aa67ALhlgO8He1KpAAXqvW5G__ucTJ_VvujJO54YPYPnvINEDeXCFWGGvUhNznl1Q6Jr4C_EeKyCGjAD5wGoFrBHz0OuUsMJCAbAyAtxwC1=w1420-h1894-s-no?authuser=0)

![Programming using Arduino IDE](https://lh3.googleusercontent.com/pw/AP1GczP0loPmWe5xnrium3ZxTDvnxVdba3Hsx6cCYEb-0ZE48nZZu4vPH8Te4XL_U07phidXAFEQQz3aJWxAK5bnbzu8SwdkddjeMjVFjkQQ2VD5wkV_WmL-Vbx9ldwDZOv-uLq06J3VDhByH0r8aVJWMiew=w1420-h1894-s-no?authuser=0)

---

## 🌐 Web Interface and Menu

We also aimed to allow drink orders to be placed over a **web interface**. Initially, GitHub Pages was considered for hosting, but the HTML site needed to be run directly from the ESP32 due to technical constraints.

The process involved:

* Creating an HTML drink selection menu
* Embedding that into the ESP32 code
* Debugging errors all day (several frustrating attempts!)
* Finally finishing the **first working version** of the web menu

![HTML code for website to order drink](https://lh3.googleusercontent.com/pw/AP1GczNIHCNkBCx0fX9Yv1cdUD2E4v2FokHKBpxZ7arsOTfLQDBmX94rlvzGPAkkdgA9Plkle3yj3Hl0dsVgoGNFp_5l4q2hw9Clv7UTRHJkNaZUuk-ZurGTdqOt0XTC1UwFGq_lGF0kcZhe2hqF58JbWBGL=w1420-h1894-s-no?authuser=0)

---

## 💡 Summary

Each team member brought their strengths to this project:

* **Web Developer:** Built and debugged the HTML menu; integrated it with the ESP32.
* **Hardware Engineer:** Constructed the BarBot frame using cardboard and tools.
* **Electronics Programmer:** Designed the circuit and wrote Arduino code for motor controls.

This wiki will keep growing as we improve our BarBot further. Stay tuned!

---

