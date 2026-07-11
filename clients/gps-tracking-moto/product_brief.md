# Product Brief — App GPS para Motocicletas

**Versión:** 1.0
**Fecha:** 2026-06-26
**Estado:** Pendiente de aprobación

---

## El problema

En Argentina se roban miles de motocicletas por mes. El proceso actual cuando te roban la moto es simple: llamás a la policía, hacés la denuncia, y rezás. Las soluciones que existen son caras, tienen apps viejas y difíciles de usar, y en muchos casos no tienen la función más importante: **poder cortar el motor de la moto a distancia**.

Los motociclistas, especialmente los que usan la moto para trabajar (delivery, mensajería), necesitan una solución que sea accesible, fácil de usar, y que realmente los ayude a recuperar su vehículo.

---

## La solución

Una **app para celular** conectada a un pequeño dispositivo GPS que se instala en la moto. El dispositivo te permite:

- Ver dónde está tu moto en tiempo real desde el celular
- Recibir una alerta instantánea si alguien mueve tu moto sin que vos lo hagas
- Cortar el motor de la moto a distancia si te la roban
- Ver el historial de recorridos de los últimos días

El dispositivo se conecta a la electricidad de la moto (como el auto eléctrico) y usa la red de datos del celular para enviar la ubicación a tu app.

---

## ¿Para quién es?

**Usuario principal:** Dueño de una motocicleta en Argentina que quiere protegerla del robo.

**Perfil típico:**
- Usa la moto todos los días (trabajo o uso personal)
- Tiene smartphone y sabe usar apps de delivery o mapas
- Vive o trabaja en zona urbana (GBA, CABA, Córdoba, Rosario)
- Le preocupa el robo — o ya le robaron la moto antes

**Primeros usuarios ideales:** Riders de delivery (Rappi, PedidosYa) — la moto es su herramienta de trabajo, cualquier hora sin ella es plata que no entra.

---

## ¿Qué hace la app? (MVP)

Estas son las funciones que va a tener la primera versión:

### 1. Mapa en tiempo real
Abrís la app y ves dónde está tu moto en el mapa, actualizándose automáticamente. Igual que ver un pin en Google Maps, pero de tu moto.

### 2. Estado de la moto
La app te muestra si la moto está encendida, apagada, o en movimiento. De un vistazo sabés qué está pasando.

### 3. Alerta de movimiento
Si la moto está estacionada y empieza a moverse sin que vos la hayas encendido, te llega una notificación al celular al instante.

### 4. Zonas seguras
Podés definir una zona en el mapa (tu casa, tu trabajo). Si la moto sale de esa zona, te avisamos.

### 5. Historial de recorridos
Podés ver los viajes de los últimos días: a dónde fue la moto, a qué hora salió y volvió.

### 6. Corte remoto de motor
Si te roban la moto, desde la app podés enviar una señal para que el motor se corte. La moto va a frenar gradualmente y no va a poder volver a encenderse hasta que vos lo autorices.

### 7. Instalación guiada
La app te lleva paso a paso para conectar el dispositivo GPS a tu moto. No necesitás saber de mecánica — si podés conectar cables de colores, podés instalar esto.

---

## ¿Qué NO hace la primera versión?

Para mantener el foco y entregar algo que funcione bien, estas funciones **no van a estar en la primera versión** pero sí están planeadas para después:

- Modo antirrobo activo (GPS cada 5 segundos + alerta a contactos)
- Compartir ubicación con un link temporal
- Asistencia en ruta / botón SOS
- Plan familia (varias motos bajo una cuenta)
- Integración con seguros

---

## ¿Cómo funciona el negocio?

**Paso 1 — Hardware:** El usuario compra el dispositivo GPS (~$30–35 USD). Se puede conseguir en MercadoLibre o nosotros lo proveemos con guía de instalación.

**Paso 2 — Suscripción mensual:** Para usar la app, se paga ~$8–12 USD por mes. Incluye la plataforma, las alertas y el soporte.

**No hay contrato:** Se puede cancelar cuando quieras.

---

## Flujos principales

### Flujo 1 — Primera vez que uso la app

```
Descargo la app
  → Me registro con email o Google
  → Sigo los pasos para instalar el dispositivo en mi moto
  → La app detecta el dispositivo automáticamente
  → Veo mi moto en el mapa por primera vez ✅
```

### Flujo 2 — Me avisaron que mi moto se movió

```
Me llega una notificación: "Tu moto se movió"
  → Abro la app
  → Veo la posición actual en el mapa
  → Decido: es un familiar (no hago nada) o es un robo
  → Si es robo: toco "Cortar motor"
  → Confirmo la acción
  → La moto se detiene ✅
  → Comparto la ubicación con la policía
```

### Flujo 3 — Quiero ver dónde estuvo mi moto ayer

```
Abro la app
  → Voy a "Historial"
  → Selecciono el día
  → Veo el recorrido en el mapa con horarios ✅
```

---

## Preguntas abiertas para validar

Antes de avanzar al diseño y desarrollo, necesito confirmar los siguientes puntos:

1. **Precio:** ¿$8–12 USD/mes te parece razonable para este servicio?
2. **Instalación:** ¿Preferirías instalar el dispositivo vos mismo con instrucciones, o necesitarías que alguien lo instale?
3. **Alerta de movimiento:** ¿Con qué frecuencia revisás dónde está tu moto durante el día?
4. **Corte de motor:** ¿Usarías el corte remoto de motor si lo tuvieras disponible?
5. **Competencia:** ¿Conocés o usaste algún sistema de tracking de moto antes? ¿Qué te gustó o no te gustó?

---

## Aprobación

| | |
|---|---|
| **Revisado por** | |
| **Fecha** | |
| **Estado** | ⬜ Aprobado / ⬜ Con observaciones / ⬜ Rechazado |
| **Observaciones** | |
