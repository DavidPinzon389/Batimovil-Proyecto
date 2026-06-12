<p align="center">
  <img src="docs/Carrito.jpeg" width="700">
</p>

<h1 align="center">🚗 Carro Autónomo con ROS2 y ESP32</h1>

![ROS2](https://img.shields.io/badge/ROS2-Jazzy-yellow)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-orange)
![ESP32](https://img.shields.io/badge/Microcontroller-ESP32-red)
![Status](https://img.shields.io/badge/Status-Finished-success)

## 📌 Descripción General

Este proyecto consiste en el desarrollo de un carro móvil controlado mediante una arquitectura distribuida basada en **ROS2** ejecutándose sobre **Linux**. La comunicación entre los diferentes componentes del sistema se realiza a través de una red WiFi, permitiendo el intercambio de información entre varios nodos encargados de funciones específicas del vehículo.

El sistema fue diseñado para demostrar conceptos de robótica móvil, comunicación distribuida, control remoto y procesamiento de información en tiempo real utilizando tecnologías modernas de software libre.

### Características principales

- Comunicación inalámbrica mediante WiFi.
- Arquitectura modular basada en ROS2.
- Desarrollo y despliegue realizado en Linux.
- Control de movimiento mediante ESP32.
- Integración de sensores para percepción del entorno.
- Diseño escalable mediante nodos independientes.

---

### LISTA DE COMPONENTES

| Cantidad | Componente           | Descripción                                                           |
|----------|----------------------|-----------------------------------------------------------------------|
| 1        | Chasis para Arduino  | Estructura principal del vehículo móvil.                              |
| 1        | ESP32                | Microcontrolador principal encargado del control y comunicación WiFi. |
| 1        | Regulador de voltaje | Adaptación y estabilización de la alimentación eléctrica.             |
| 1        | Sensor ultrasónico   | Medición de distancias y detección de obstáculos.                     |
| Varios   | Jumpers              | Conexiones eléctricas entre los distintos componentes.                |
| 4        | Ruedas               | Sistema de desplazamiento del vehículo.                               |
| 3        | Baterías Li-ion 3.7V | Fuente de alimentación principal del sistema.                         |
| 1        | Driver de motores    | Control de velocidad y dirección de los motores.                      |
| 1        | Soporte para ESP32   | Estructura de fijación para el microcontrolador.                      |

# 🏗️ Arquitectura de Nodos

El sistema está compuesto por los siguientes nodos ROS2:

## 🔹 Nodo Inicio

**Descripción:**

> Es el nodo que inicia todo el sistema que hace funcionar al carro, se puede decir que es el nodo principal.

---

## 🔹 Nodo Decisión

**Descripción:**

> El nodo de decisión es el encargado de supervisar la seguridad del movimiento del carro a control remoto mediante la integración de la información proveniente de los motores y del sensor de distancia. Este nodo recibe las velocidades deseadas de los motores a través del tópico `/control_motores` y la distancia medida por el sensor ultrasónico mediante el tópico `/distancia`. Su función principal es evaluar continuamente si existe un obstáculo cercano frente al vehículo; si detecta un objeto a menos de 15 cm, bloquea automáticamente cualquier comando que implique avanzar, estableciendo en cero las velocidades positivas de ambos motores. Posteriormente, publica las velocidades corregidas en el tópico `/motores_final`, garantizando que el carro no colisione con obstáculos mientras mantiene la capacidad de detenerse o retroceder. Gracias a esta lógica, el nodo actúa como una capa de seguridad que toma decisiones en tiempo real antes de enviar las órdenes definitivas al sistema de tracción.


---

## 🔹 Nodo Audio

**Descripción:**

> Este nodo de ROS 2 (Jazzy) se encarga de gestionar la reproducción de audio en el vehículo a control remoto mediante la suscripción al tópico `/control_audio`. Cuando recibe un mensaje de tipo `String`, verifica si el contenido coincide con alguno de los comandos de audio definidos en el diccionario `SONIDOS`. Si encuentra una coincidencia, carga y reproduce el archivo de sonido correspondiente utilizando la librería Pygame. De esta manera, el sistema permite activar efectos de sonido o mensajes de voz de forma remota desde otros nodos del robot. Este nodo aporta una interfaz de retroalimentación auditiva que mejora la interacción y el monitoreo del estado del vehículo durante su operación.

---

## 🔹 Nodo Joy

**Descripción:**

> El nodo **Joy** constituye la interfaz principal entre el control inalámbrico y el sistema de navegación del carro a control remoto. Su función es recibir los datos del joystick mediante el tópico `/joy`, proporcionado por el paquete estándar de ROS 2 para dispositivos de control. A partir de las posiciones de los ejes del control, el nodo calcula las velocidades de los motores izquierdo y derecho utilizando un esquema de conducción diferencial, permitiendo que el vehículo avance, retroceda y gire de manera suave y precisa. Además, incorpora una zona muerta en los joysticks para evitar movimientos involuntarios causados por pequeñas variaciones en la señal. El nodo también monitorea el estado de un botón específico del control, el cual, al ser presionado, genera un comando de audio que es enviado al tópico `/control_audio`. Finalmente, publica continuamente las velocidades calculadas en el tópico `/control_motores`, actuando como el generador principal de comandos de movimiento y entretenimiento del vehículo dentro de la arquitectura ROS 2 Jazzy.


---

## 🔹 Nodo WiFi

**Descripción:**

> El nodo **WiFi** actúa como puente de comunicación entre el ecosistema ROS 2 Jazzy que se ejecuta en el computador y el microcontrolador ESP32 instalado en el vehículo. Su función principal es recibir las velocidades finales de los motores desde el tópico `/motores_final` y transmitirlas al ESP32 mediante comunicación inalámbrica utilizando el protocolo UDP. Paralelamente, el nodo mantiene un canal de recepción para obtener las mediciones de distancia enviadas por el sensor ultrasónico conectado al ESP32. Una vez recibidos estos datos, los procesa y los publica en el tópico `/distancia`, permitiendo que otros nodos, como el nodo de decisión, puedan utilizarlos para evitar colisiones. Gracias a esta arquitectura bidireccional, el nodo WiFi garantiza el intercambio continuo de información entre el sistema de control de alto nivel y la electrónica embarcada del vehículo, posibilitando una operación remota eficiente y segura.

---
## Nodos del sistema

| Nodo | Función | Publica | Se suscribe |
|--------|----------|----------|-------------|
| Inicio | Inicialización del sistema y lanzamiento de procesos. | `/start` | - |
| Decisión | Procesa la información recibida y determina las acciones del vehículo. | `/cmd_vel` | `/distance`, `/play`, `/wifi_data` |
| Audio | Gestiona la reproducción de mensajes o sonidos. | `/audio_status` | `/audio_command` |
| Play | Gestiona la activación y desactivación del vehículo. | `/play_status` | `/start` |
| WiFi | Comunicación entre el ESP32 y ROS2 mediante red inalámbrica. | `/wifi_data` | `/cmd_vel` |

## Funcionamiento

🎥 Video completo:
> https://youtube.com/shorts/qB_Nc7-UlUo?feature=share

