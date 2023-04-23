# Decisión arquitectónica 05 (Eliminación del API REST)
Decisión tomada el 21/04/2023

## Decisión tomada
Se prescindirá del uso de la API REST.

## Justificación
Durante las últimas semanas, se desarrollaron paralelamente dos versiones de la aplicación: [una](https://github.com/Arquisoft/lomap_es4a/tree/nodejs) con webapp y restapi, y [otra](https://github.com/Arquisoft/lomap_es4a/tree/develop) con webapp únicamente. Tras realizar pruebas de rendimiento y haberlo discutido con todos los miembros del grupo, se ha llegado a la conclusión de que lo mejor es prescindir de la restapi, ya que su uso ralentiza demasiado la aplicación.

## Ventajas:
* Aumento de la velocidad de acceso a los pods.
* Alcance del atributo de calidad de eficiencia.
* Mayor velocidad de desarrollo de la aplicación.
* Permite centrar esfuerzos en menos tecnologías (ya no es necesario el uso de Node.js).

## Inconvenientes:
* Aumenta el acoplamiento entre el acceso a pods y la representación gráfica de los datos.