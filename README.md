# Román Martín

Desarrollador backend y fullstack en Mendoza. Trabajo principalmente con Java y Spring Boot, también con Node.js y TypeScript, y cuando hace falta armo el frontend en React o la app en Kotlin.

Desde 2025 estoy en el Área de Desarrollo y Sistemas de la Municipalidad de la Ciudad de Mendoza, modernizando sistemas que todavía dependen de Oracle y armando integraciones de pago. Por fuera, hago software para negocios reales: lo desarrollo, lo despliego en mi propio VPS con Docker y me ocupo de que siga andando (y de venderlo).

Soy Técnico Universitario en Programación (UTN).

## Municipalidad de la Ciudad de Mendoza
Fullstack & Backend Developer · 2025 – actualidad

Una parte grande del trabajo pasa antes del código: relevar con Tesorería, Comercio y RR.HH. qué necesitan y cómo trabajan hoy. Después me encargo del diseño, la implementación y la puesta en producción.

**Débito automático con Mercado Pago**
Hice el back y el front del sistema de adhesión al débito automático para el cobro de tributos, a partir de lo relevado con Tesorería. Usa CardPayment Brick para cargar y validar la tarjeta, webhooks para enterarse de cada pago y archivos de lotes que se envían por SFTP. Como cada tributo pide datos distintos del contribuyente, modelé la base con EAV, y las peticiones van firmadas criptográficamente.

**B-Comercio (inspecciones comerciales)**
Backend en Node.js y TypeScript para que los inspectores hagan las inspecciones y emitan las actas desde el campo, en digital. Los registros históricos siguen en Oracle y lo nuevo se guarda en MongoDB, así que buena parte del trabajo fue hacer convivir las dos cosas.

**Autogestión del empleado**
Refactoricé sistemas internos de RR.HH. que mezclaban Oracle y MySQL, unificándolos con varios datasources dentro de una misma app Spring Boot. Agregué login y permisos por rol con JWT, notificaciones y generación de documentación legal desde React.

## Lo que tengo en producción

**Maderera Bahía**
Sistema hecho a medida para una maderera. Cubre la venta en mostrador, el stock, el despacho desde el depósito y precios en más de una moneda. Además de la web de administración, los operarios usan una app Android nativa desde el depósito.
`Java 21 · Spring Boot 3 · MySQL · React · TypeScript · Kotlin · Docker`

**Aurex**
Para entrenadores personales: control de asistencias, cuotas, rutinas armadas para cada alumno y un visor anatómico en 3D. El backend corre en mi servidor y se sincroniza con una app Android para usar directamente en el gimnasio.
`Java 21 · Spring Boot 3 · MySQL · React · Kotlin`

**[TinMarket](https://tinmarket.com.ar)**
Sistema de caja e inventario para kioscos y minimercados. Lo pensé para lo que más tiempo les lleva: cobrar rápido con lector de código de barras y actualizar muchos precios de una sola vez cuando cambian las listas. Es multi-tenant, así que cada comercio ve solo sus datos y sumar un cliente nuevo no implica levantar otra instancia.
`Java 21 · Spring Boot 3 · Spring Security + JWT · JPA · MySQL · React · Vite · Tailwind`

## Herramientas

**Backend:** Java, Spring Boot, Spring Security, JPA, Node.js, Express, TypeScript
**Frontend y mobile:** React, Vite, Tailwind, Kotlin
**Bases de datos:** MySQL, Oracle, MongoDB
**Integraciones:** Mercado Pago (CardPayment Brick, webhooks), SFTP
**Infra:** Docker, Nginx, Ubuntu, Vercel, Git

## Contacto

[LinkedIn](https://www.linkedin.com/in/roman-martin-0594ba370) · romanfacultad1@gmail.com
