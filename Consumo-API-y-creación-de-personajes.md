# NBA API

## Consumo balldontlie API
De la API se extrae datos y estadísticas avanzadas de la ultima temporada terminada de la NBA de 24 jugadores seleccionados. También se extrae la información de los 30 equipos actuales de la NBA. Los 24 jugadores fueron seleccionados por mi, eligiendo a mas o menos a los 24 mejores de la liga. También tuve en cuenta los roles, ya que elegi 8 capitanes (jugadores conocidos con mucha jerarquia), 8 atacantes (jugadores con buen tiro, agilidad y velocidad) y 8 defensores (jugadores de gran tamaño y estatura y con buenas estadísticas de defensa).

### Datos y estadísticas de jugadores extraídas de la API
#### Datos
- id (numero identificador del jugador en la API)
- firstName
- lastName
- jerseyNumber (numero de camiseta usado)
- country (nacionalidad)
- team (equipo en el que juega)
#### Estadísticas
- fg (field goals - porcentaje de tiros de campo convertidos por partido)
- fg3 (field goals 3pts - porcentaje de tiros de 3 puntos convertidos)
- ft (free throw - porcentaje de tiros libres convertidos)
- ast (assists - promedio de asistencias por partido)
- to (turnover - promedio de perdidas por partido)
- stl (steals - promedio de robos por partido)
- dreb (deffensive rebounds - promedio de rebotes defensivos ganados por partido)
- blk (blocks - promedio de bloqueos por partido)

# Creacion de personajes
Usando los datos y las estadísticas de la API se crea cada personaje. Se asignan los datos a los personajes y las estadisticas se simplifican a solo 4 (2 de ataque y 2 de defensa): tiro, creacion, defensaPerimetro y defensaInterior. Las formulas cambian dependiendo el rol del personaje.

### Formulas estadisticas
#### Capitanes
- tiro: [(4 * fg) + (3 * fg3) + (1.6 * ft)] * 1.8
- creacion: ast / to * 3.5 
- defensaPerimetro: stl * 6
- defensaInterior: (0.7 * dreb) + (0.7 * blk)
#### Atacantes
- tiro: [(5 * fg) + (3 * fg3) + (1.8 * ft)] * 1.8
- creacion: ast / to * 3.5 
- defensaPerimetro: stl * 7
- defensaInterior: (0.7 * dreb) + (0.7 * blk)
#### Defensores
- tiro: [(4 * fg) + (3 * fg3) + (1.6 * ft)] * 1.6
- creacion: ast / to * 3.5
- defensaPerimetro: stl * 5
- defensaInterior: (0.6 * dreb) + (0.6 * blk) * 2