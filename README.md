<p align="center">
  <img src="docs/carro.gif" width="700">
</p>

<h1 align="center">🚗 Carro Autónomo con ROS2 y ESP32</h1>

![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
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

> Es el nodo que de acuerdo a la data que recolecta los datos y de acuerdo a ellos toma una decisión de a que dirección ir.

---

## 🔹 Nodo Audio

**Descripción:**

> Nodo diseñado exclusivamente para poner el audio que uno desea para darle estetica al carro.

---

## 🔹 Nodo Joy

**Descripción:**

> Nodo diseñado para configurar el mando (Botones y joystick para el manejo a control remoto del carrito).

---

## 🔹 Nodo WiFi

**Descripción:**

> El nodo que permite la conexión de la ESP32 para que todo se pueda ejecutar y conectar correctamente.
---

# 🎥 Video de Demostración

Puede visualizar el funcionamiento completo del vehículo en el siguiente enlace:

🔗 **Video en YouTube:**

> https://youtube.com/shorts/qB_Nc7-UlUo?feature=share

