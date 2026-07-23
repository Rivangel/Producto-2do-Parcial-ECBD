# Resumen Ejecutivo: Predicción de Deserción Estudiantil

## ¿Qué problema se analizó?

La deserción estudiantil es costosa para cualquier institución educativa: representa pérdida de ingresos, recursos invertidos en estudiantes que no se gradúan, y un impacto negativo en el futuro de cada estudiante que abandona sus estudios. Analizamos información de **4,424 estudiantes** de una institución de educación superior —su situación socioeconómica, su trayectoria académica previa y su desempeño en el primer y segundo semestre— para construir una herramienta que **identifique con anticipación qué estudiantes tienen mayor riesgo de abandonar sus estudios**, y así permitir que la institución intervenga a tiempo.

## ¿Qué se descubrió?

1. **El rendimiento académico temprano es la señal de alerta más clara.** Los estudiantes que no logran aprobar materias en su primer o segundo semestre tienen un riesgo de deserción muchísimo más alto que quienes sí lo logran. Esta es, por lejos, la variable más importante detectada.

2. **La situación financiera importa tanto como el desempeño académico.** Estudiantes con matrícula atrasada, con deudas pendientes, o sin beca, desertan en una proporción notablemente mayor que quienes están al día con sus pagos o cuentan con apoyo financiero. Esto sugiere que una parte relevante de la deserción no es por falta de capacidad académica, sino por presión económica.

3. **Se construyó un modelo predictivo confiable.** El modelo entrenado logra identificar correctamente a **8 de cada 10 estudiantes** que efectivamente terminan desertando, evaluado sobre estudiantes que el modelo nunca "vio" durante su construcción (una prueba honesta de qué tan bien funcionaría en la práctica). Además de dar una respuesta de "riesgo sí/no", el modelo entrega una **probabilidad de riesgo** para cada estudiante, lo que permite priorizar a quién atender primero cuando los recursos de apoyo son limitados.

4. **El modelo prioriza no dejar pasar casos reales de riesgo.** Se calibró deliberadamente para minimizar los casos de estudiantes que van a desertar y el modelo no detecta, aceptando a cambio que ocasionalmente se generen alertas sobre estudiantes que en realidad no iban a desertar. Esta decisión se tomó porque el costo de no detectar a tiempo a un estudiante en riesgo real es mayor que el costo de ofrecer apoyo preventivo a alguien que quizás no lo necesitaba estrictamente.

## ¿Qué se recomienda hacer con esta información?

- **Implementar un sistema de alerta temprana** basado en este modelo, que se active automáticamente al finalizar cada corte parcial del semestre (o al menos al cierre del primer semestre), señalando a los estudiantes con mayor probabilidad de deserción.
- **Dirigir dos tipos de intervención en paralelo:** apoyo académico (tutorías, asesoría de estudio) para estudiantes con bajo rendimiento en materias aprobadas, y apoyo financiero (planes de pago flexibles, becas de emergencia) para estudiantes con atrasos en matrícula o deudas.
- **Priorizar recursos usando la probabilidad de riesgo**, no solo la alerta binaria: los estudiantes con probabilidad de deserción muy alta (cercana al 100%) deberían recibir atención inmediata, mientras que los casos intermedios pueden entrar a un seguimiento preventivo menos urgente.
- **Monitorear y reentrenar el modelo periódicamente** (por ejemplo, cada año académico), ya que los patrones de deserción pueden cambiar con el tiempo (nuevas políticas de becas, condiciones económicas, cambios en la población estudiantil).

Este modelo es un punto de partida sólido, no una solución definitiva: su valor está en dirigir la atención institucional hacia los estudiantes correctos, en el momento correcto, y no en tomar decisiones automáticas sin criterio humano de por medio.
