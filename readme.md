# Práctica RA5 · a+b — Datos e información

## 1) Caso
- Sistema: Plataforma de streaming tipo Netflix  
- Contexto: Usuarios consumen contenido (series, películas) y el sistema analiza su comportamiento para recomendar contenido personalizado.

## 2) Datos
- ID de usuario  
- Tiempo de visualización de una serie  
- Género del contenido visto  
- Dispositivo utilizado (móvil, TV, PC)  
- Hora de conexión  
- Número de episodios vistos  
- Valoración (like/dislike)

## 3) Información
- El usuario prefiere series de acción y ciencia ficción  
- El mejor horario para recomendar contenido es por la noche  
- El usuario abandona series después del episodio 2  

## 4) Diferencia
- Dato: Es un valor bruto sin contexto (ej: “usuario vio 3 episodios”).  
- Información: Es el resultado de interpretar los datos (ej: “el usuario está interesado en esta serie pero pierde interés rápido”).  

En resumen: los datos son hechos aislados, mientras que la información tiene significado y utilidad para tomar decisiones.

## 5) Ciclo del dato
- Captura: La app registra automáticamente la actividad del usuario  
- Almacenamiento: Los datos se guardan en bases de datos en servidores  
- Procesamiento: Se organizan y limpian (eliminar duplicados, errores)  
- Análisis: Algoritmos detectan patrones de consumo  
- Uso: Se generan recomendaciones personalizadas  
- Eliminación: Datos antiguos o innecesarios se eliminan o archivan  

## 6) Aplicación
- Decisiones:  
  - Recomendar nuevas series  
  - Mostrar contenido destacado  
  - Enviar notificaciones personalizadas  

- Valor:  
  Transformar datos en información permite mejorar la experiencia del usuario, aumentar el tiempo de uso y fidelizar clientes.  

Sin este proceso, la plataforma no sabría qué contenido mostrar.

## 7) Tabla
| Dato | Información |
|------|-------------|
| Usuario vio 5 películas | Prefiere ver películas frecuentemente |
| Se conecta a las 22:00 | Usa la app principalmente por la noche |
| Ve contenido de terror | Le gusta el género de terror |

## 8) Diagrama

Usuario → App → Base de datos → Procesamiento → Análisis → Decisión

## 9) Problemas
- Problema 1: Datos incorrectos (ej: errores de registro)  
  - Solución 1: Validación automática de datos  

- Problema 2: Datos incompletos  
  - Solución 2: Limpieza y enriquecimiento de datos  

## 10) Fuente
- Enlace: https://www.ibm.com/topics/data-analytics
