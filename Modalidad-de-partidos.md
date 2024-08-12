# Modalidad de partido
Un partido consiste en 4 cuartos con 10 ataques (5 cada equipo), al finalizar el ataque 10 termina el cuarto y empieza el siguiente, hasta finalizar los 4 cuartos. En caso de empate se juega de a un cuarto extra hasta que un equipo gane.
Gana el equipo que anote mas puntos en total.

## Ataques
Los ataques son la forma que tiene cada equipo de anotar puntos. Se hacen cálculos por probabilidades que son afectados por las estadísticas de ataque del equipo atacante y las de defensa del equipo defensor. Las probabilidades también son afectadas por el factor suerte de cada equipo que cambia aleatoriamente en cada ataque y puede afectar de manera positiva o negativa a las probabilidades.

### Intentos de conversión
Los intentos de conversión son los tiros que intenta hacer el equipo atacante para poder anotar puntos.
#### Tipos de conversión
- Bandeja
- Dunk
- Triple
- Tiro libre (solo si hay una falta previa)
#### Formulas de calculo de probabilidad de conversión
Estas formulas se utilizan para calcular la probabilidad que tiene el equipo atacante de convertir. Parte de un porcentaje base que se ve afectado por el bonusEstadisticas (estadísticas de ataque del equipo) y por el factorSuerte (un factor aleatorio que puede sumar o restar 5 a la probabilidad final).
Cada tipo de conversión tiene su formula ya que es mucho mas probable que se convierta una bandeja que un triple, por ejemplo.
- Bandeja: 60% + 0.5 * bonusEstadisticas +/- factorSuerte
- Dunk: 40% + 0.5 * bonusEstadisticas +/- factorSuerte
- Triple: 30% + 0.5 * bonusEstadisticas +/- factorSuerte
- Tiro libre: 70% + 0.5 * bonusEstadisticas +/- factorSuerte

El bonusEstadisticas también depende del tipo de conversión, ya que hay algunos que necesitan mas creación que tiro, o mas tiro que creación.
- Bandeja: 30% tiro - 70% creacion
- Dunk: 30% tiro - 70% creacion
- Triple: 75% tiro - 25% creacion
- Tiro libre: 100% tiro

### Intentos de defensa
Antes de calcular la probabilidad de conversión, se calcula una probabilidad de exito de la defensa, que, de la misma forma que la probabilidad de conversión, se calcula partiendo de un porcentaje base que se ve afectado por el bonusEstadisticas (defensaPerimetro y defensaInterior) del equipo defensor y por el factorSuerte.
#### Tipos de defensa
- Bloqueo
- Robo
#### Probabilidad de elección del tipo de defensa
La elección del tipo de defensa se hace de manera aleatoria con probabilidades que dependen del tipo de ataque.
- Bandeja:
  - Bloqueo 75%
  - Robo 25%
- Dunk:
  - Bloqueo 70%
  - Robo 30%
- Triple:
  - Bloqueo 60%
  - Robo 40%
#### Porcentaje base de éxito de defensa
El porcentaje base en el que se calcula la probabilidad final depende del tipo de ataque y del tipo de defensa elegido.
- Bandeja:
  - Bloqueo 25%
  - Robo 15%
- Dunk:
  - Bloqueo 20%
  - Robo 10%
- Triple:
  - Bloqueo 10%
  - Robo 5%
#### Formulas de calculo de probabilidad de exito de la defensa
- Bloqueo: porcentajeBase + 0.1 * (defensaPerimetro + defensaInterior) +/- factorSuerte
- Robo: porcentajeBase + 0.2 * defensaPerimetro +/- factorSuerte

### Faltas
Si se realiza un intento de defensa, hay una probabilidad que se cometa una falta y se cobre un tiro libre a favor del equipo atacante.

#### Probabilidad de falta
- Bloqueo: 15% - 0.2 * (defensaPerimetro + defensaInterior)
- Robo: 10% - 0.2 * (defensaPerimetro + defensaInterior)

### Rebotes
Si un intento de conversión es fallado, se pone en disputa el rebote y si el equipo atacante gana el rebote, se realiza otro ataque con una menor probabilidad de conversión.
#### Probabilidad de ganar el rebote:
- Equipo defensor: 70%
- Equipo atacante: 30%