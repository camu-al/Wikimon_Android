
# 📕 Wikimon – Enciclopedia Interactiva Móvil

![Status](https://img.shields.io/badge/Status-Completado-green)
![Category](https://img.shields.io/badge/Category-Entretenimiento_/_Consulta-purple)
![Stack](https://img.shields.io/badge/Stack-Kotlin_|_Retrofit2_|_Coroutines-blue)

**Wikimon** es una aplicación móvil nativa para Android desarrollada con **Kotlin**, diseñada para consultar y explorar información enciclopédica sobre criaturas mediante el consumo de una API REST externa.

El proyecto se centra en ofrecer una experiencia de consulta fluida, con búsquedas dinámicas, carga asíncrona de información y una interfaz adaptada a los principios de Material Design.

---

## 🎯 Propósito del Proyecto

El objetivo de Wikimon es desarrollar una aplicación Android capaz de consumir información de servicios web externos y presentarla de forma organizada, eficiente y accesible.

Se puso especial énfasis en tres aspectos:

* **Integración de APIs REST:** conexión con servicios externos mediante Retrofit 2 y procesamiento de respuestas JSON.
* **Búsqueda y Filtrado:** implementación de búsquedas dinámicas para localizar criaturas según distintos criterios.
* **Gestión Asíncrona:** utilización de Kotlin Coroutines para realizar operaciones de red sin bloquear la interfaz de usuario.

## 📱 Funcionalidades Principales

### 🔎 Consulta y Búsqueda

* Consulta de información enciclopédica sobre criaturas.
* Visualización de listados con sus datos principales.
* Búsqueda dinámica de elementos.
* Filtrado por nombre, tipo o atributos.
* Acceso a información detallada de las criaturas.

### 🌐 Integración con Servicios Externos

* Consumo de endpoints REST.
* Procesamiento de respuestas JSON.
* Carga asíncrona de datos.
* Gestión de estados de carga, éxito y error.

### 🎨 Experiencia de Usuario

* Interfaz nativa para dispositivos Android.
* Listados dinámicos mediante RecyclerView.
* Actualización eficiente de elementos mediante DiffUtil.
* Componentes visuales basados en Material Design.
* Navegación y presentación de información adaptadas a dispositivos móviles.

---

## 📐 Arquitectura del Sistema

Wikimon sigue una arquitectura por capas basada en el patrón **Repository**, separando la interfaz de usuario de la gestión del estado y del acceso a los datos externos.

Se utilizan componentes como **ViewModel**, **StateFlow** y **Kotlin Coroutines** para organizar el flujo de información y mantener la interfaz reactiva.

```mermaid
graph TD
    A["UI Layer - Activities / Views"] --> B["ViewModel / StateFlow"]
    B --> C["Repository Layer"]
    C --> D["Network Service - Retrofit2 / OkHttp"]
    D --> E["External REST API"]

    style A fill:#3DDC84,stroke:#333,color:#fff
    style B fill:#0073E6,stroke:#333,color:#fff
    style C fill:#6DB33F,stroke:#333,color:#fff
    style D fill:#336791,stroke:#333,color:#fff
    style E fill:#FF9900,stroke:#333,color:#000
```

Esta organización permite separar responsabilidades, facilitar el mantenimiento del código y gestionar las peticiones de red sin afectar a la fluidez de la aplicación.

## 💻 Implementación Técnica

### 🛠️ Capa de Red y Datos (Network Layer)

* **Retrofit 2:** definición y consumo de endpoints REST para recuperar información desde servicios externos.
* **OkHttp:** gestión de las conexiones y peticiones HTTP.
* **Gson:** procesamiento de las respuestas JSON y conversión a objetos Kotlin.
* **Kotlin Coroutines:** ejecución de operaciones asíncronas, utilizando `Dispatchers.IO` para evitar bloquear el hilo principal.
* **Repository Pattern:** centralización del acceso a los datos y separación entre la lógica de red y la interfaz.
* **Coil / Glide:** carga y visualización optimizada de imágenes.

### 🎨 Interfaz de Usuario (UI Layer)

* **Android SDK:** desarrollo de la aplicación móvil nativa.
* **Material Design:** utilización de componentes y principios visuales de Android para mantener una interfaz coherente.
* **ViewBinding:** acceso seguro a los elementos de las vistas.
* **RecyclerView:** representación eficiente de listados de criaturas.
* **DiffUtil:** actualización optimizada de elementos en las listas.
* **Búsqueda Dinámica:** filtrado en tiempo real de los resultados.

### ⚙️ Gestión del Estado

* **ViewModel:** gestión de los datos y del estado de las pantallas.
* **StateFlow:** observación y actualización reactiva del estado.
* **Kotlin Coroutines:** coordinación de tareas asíncronas y operaciones de red.
* **Estados de UI:** tratamiento de situaciones de carga, éxito y error.

## 🛠️ Stack Tecnológico

| Categoría | Herramientas / Tecnologías |
|-----------|-----------------------------|
| **Lenguaje** | Kotlin |
| **Plataforma** | Android |
| **Networking** | Retrofit 2, OkHttp, Gson |
| **Asincronía** | Kotlin Coroutines |
| **UI Framework** | Android SDK, Material Design, ViewBinding |
| **Listados** | RecyclerView, DiffUtil |
| **Gestión del estado** | ViewModel, StateFlow |
| **Carga de imágenes** | Coil / Glide |
| **Arquitectura** | MVVM, Repository Pattern |
| **Herramientas** | Android Studio, Git, GitHub |

## 📸 Galería de la Aplicación

Capturas de las principales pantallas de Wikimon.

<!--
Añade aquí capturas reales de la aplicación cuando estén disponibles.

Puedes subirlas a GitHub o guardarlas en docs/screenshots/.

Ejemplo:

<table align="center">
  <tr>
    <td align="center">
      <img src="docs/screenshots/inicio.png" width="220" alt="Pantalla principal" /><br>
      <sub>Pantalla principal</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/busqueda.png" width="220" alt="Búsqueda de criaturas" /><br>
      <sub>Búsqueda</sub>
    </td>
    <td align="center">
      <img src="docs/screenshots/detalle.png" width="220" alt="Detalle de criatura" /><br>
      <sub>Detalle de criatura</sub>
    </td>
  </tr>
</table>

Elimina los comentarios HTML cuando hayas añadido las imágenes.
-->

---

## 👤 Contacto

<div align="left">
  <a href="https://www.linkedin.com/in/camu-al/" target="_blank">
    <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0077B5&logoColor=white&style=flat" height="40" alt="LinkedIn" />
  </a>

  <a href="mailto:camudeveloper@gmail.com">
    <img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&style=flat" height="40" alt="Email" />
  </a>
</div>
