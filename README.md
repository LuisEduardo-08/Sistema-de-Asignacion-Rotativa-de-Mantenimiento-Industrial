# Sistema de Asignación Rotativa de Mantenimiento Industrial

Proyecto 09 · C# Windows Forms

**Integrantes:**

- Luis Eduardo Mendoza Romero ([LuisEduardo-08](https://github.com/LuisEduardo-08))
- Carlos Damián Nava Solís ([21292702-svg](https://github.com/21292702-svg))
- Aldo David Cruz Jaimes ([21268940-blip](https://github.com/21268940-blip))

## Descripción

Programa que reparte órdenes de mantenimiento entre técnicos por turnos, usando una **lista circular** hecha desde cero.
Cada orden nueva se le asigna al técnico en turno y el turno pasa al siguiente. Después del último técnico, se regresa al primero.

## Qué hace

- Agregar y retirar técnicos.
- Asignar órdenes preventivas o correctivas por turnos.
- Mostrar la ronda de técnicos en un dibujo circular.
- Comparar la lista propia contra `Queue` y `LinkedList` de .NET.

## Tecnologías

C# · .NET 8 · Windows Forms · Visual Studio 2026

## Estructura del proyecto

- Dominio
- Contratos
- Estructuras
- Adaptadores
- Modelos
- Repositorios
- Servicios
- Presentación
- Recursos

## Avance

| Día | Fecha | Avance | Estado |
|---|---|---|---|
| 1 | 24 nov | README | Listo |
| 2 | 25 nov | Proyecto base y clases del dominio (Tecnico y órdenes) | Pendiente |
| 3 | 26 nov | Lista circular propia y comparación con Queue y LinkedList | Pendiente |
| 4 | 27 nov | Repositorio, servicio de asignación y colores del tema | Pendiente |
| 5 | 28 nov | Pruebas de rendimiento (benchmark) | Pendiente |
| 6 | 29 nov | Formulario y dibujo de la ronda circular | Pendiente |
| 7 | 30 nov | Eventos del formulario y versión final | Pendiente |