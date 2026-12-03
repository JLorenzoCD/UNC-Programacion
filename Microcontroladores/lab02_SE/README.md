# Laboratorio 2: Fundamentos sobre Sistemas Embebidos

- Materia: Sistemas de instrumentalización - Famaf
- Alumno: José Lorenzo Canovas
- Año: 2026
- Microcontrolador utilizado: STM32F407G-Disc1

---

> Nota: Las explicaciones de las implementaciones se colocaron en comentarios. Para optimizar la lectura del informe y evitar redundancias, las explicaciones de código y conclusiones de los primeros ejercicios se aplican a los desafíos que les siguen, detallando en estos últimos únicamente las modificaciones y comportamientos novedosos.

# Desafió 1
Conclusiones: El hardware genera ruido al ser utilizado (o rebote mecánico), por lo que si se está obteniendo datos del mismo, es necesario realizar algún tipo de filtro.

#### `main.c - func main`
```C
// ...

while (1)
{
	// ¿Se presiono el botón de usuario?
	if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET) {
		HAL_Delay(50); // Espero 50ms

		// ¿Entro por ruido?
		if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET) {
			// Prendo/Apago leds
			HAL_GPIO_TogglePin(GPIOD, LD3_Pin|LD4_Pin|LD5_Pin|LD6_Pin);

			// Espero que el usuario (lento para el procesador) deje
			// presionar el botón
			while(HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET);
		}
	}
}

// ...
```

# Desafió 2
Conclusiones: Se debe evitar bloquear el loop infinito del main, por lo que, se debe debe de utilizar programación no bloqueante (eventos, estados, otros métodos similares). Si hay eventos cada x tiempo, se puede almacenar en una variable el ultimo evento y consultar el tiempo transcurrido es mayor o igual a x. Para evitar hacer cálculos raros por overflow, se calcula el tiempo transcurrido como el actual menos el anterior. Como el procesador es rápido para prender y apagar el led, si hay ruido y lo enciende/apaga, entonces no lo notamos (pero si sucede).

#### `main.c - func main`
```C
// ...

// Variable para almacenar tick de ultimo encendido/apagado del led
uint32_t prevMillis = 0;
while (1)
{
	uint32_t currMillis = HAL_GetTick(); // Tick actual

	// ¿Pasaron aprox. 250ms?
	if (currMillis - prevMillis >= 250) {
		// Actualizo variable y enciendo/apago led
		prevMillis = currMillis;
		HAL_GPIO_TogglePin(GPIOD, LD6_Pin);
	}

	// ¿El usuario esta tocando el botón?
	if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET) {
		HAL_GPIO_WritePin(GPIOD, LD4_Pin, GPIO_PIN_SET); // Enciendo led
	} else {
		HAL_GPIO_WritePin(GPIOD, LD4_Pin, GPIO_PIN_RESET); // Apago led
	}
}

// ...
```

# Desafió 3
Conclusiones: Un mismo evento puede tener diferente lógica utilizando estados. El antirrebote del botón de usuario podría haberlo hecho sin ser bloquearte (aunque lo hice asi, y el enunciado lo permitía) si hubiese guardado el ultimo estado del botón y compararlo con el actual, y luego revisar si el cambio se ha hecho por lo menos durante mas de 50ms. Podría utilizar funciones y variables con `static` para mejorar la lectura del código.

#### `main.c - func main`
```C
// ...
// Variable para indicar que juego luces hacer
uint8_t state = 0;

// Variable para almacenar tick de ultimo (encendido/apagado) o
// (presionado/no presionado) del (led/botón)
uint32_t prevMillisUserBtn = 0;
uint32_t prevMillisBlink = 0;
while (1)
{
	uint32_t currMillis = HAL_GetTick();

	// ¿El usuario presiono el botón y fue por lo menos 50ms luego de otra
	// ocasión en la que lo presiono?
	if (
		HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET &&
		currMillis - prevMillisUserBtn >= 50
	) {
		HAL_GPIO_WritePin(GPIOD, LD3_Pin|LD4_Pin|LD5_Pin|LD6_Pin, GPIO_PIN_RESET);

		// Bloqueo atrevido, pero permitido por enunciado
		while(HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET);

		prevMillisUserBtn = currMillis;
		state = (state + 1) % 3; // Actualizo a estado siguiente
	}

	// ¿Cual juego de luces debe hacer el micro?
	switch (state) {
	case 0:
		HAL_GPIO_WritePin(GPIOD, LD3_Pin|LD4_Pin|LD5_Pin|LD6_Pin, GPIO_PIN_RESET);
		break;
	case 1:
		// ¿Paso 1s desde el ultimo encendido/apagado de este juego de luz?
		if (currMillis - prevMillisBlink >= 1000) {
			prevMillisBlink = currMillis;
			HAL_GPIO_TogglePin(GPIOD, LD3_Pin|LD4_Pin|LD5_Pin|LD6_Pin);
		}
		break;
	case 2:
		// ¿Paso 100ms desde el ultimo encendido/apagado de este juego de luz?
		if (currMillis - prevMillisBlink >= 100) {
			prevMillisBlink = currMillis;
			HAL_GPIO_TogglePin(GPIOD, LD3_Pin|LD4_Pin|LD5_Pin|LD6_Pin);
		}
		break;
	}
}

// ...
```

# Desafió 4
Conclusiones: En el micro puedo delegar ciertas tareas como el realizar un evento cada cierto tiempo a los periféricos (en este caso, un timer); lo que simplifica el código, pero posiblemente dificulte el debuguear . Al utilizar flags, en necesario seguir realizando polling en el código background del micro. Aunque en el background nos quitamos del medio el hacer cuentas de tiempo, el bucle principal sigue atado a revisar la bandera, lo que idealmente se resolvería con interrupciones.

#### `main.c - func main`
```C
// ...

// Se inicia el contador del timer, con la bandera baja desde el inicio
HAL_TIM_Base_Start(&htim2);
__HAL_TIM_CLEAR_FLAG(&htim2, TIM_FLAG_UPDATE);

// Variable para saber el juego de luces a hacer
uint8_t state = 0;
while (1)
{
	// ¿El timer me levanto la flag? Es decir, ¿pasaron 100ms?
	if (__HAL_TIM_GET_FLAG(&htim2, TIM_FLAG_UPDATE) != RESET) {
		// Bajo la flag
		__HAL_TIM_CLEAR_FLAG(&htim2, TIM_FLAG_UPDATE);

		// Se apagan los leds utilizados, cosa de evitar
		// comportamientos inesperados al cambiar el juego de luz
		HAL_GPIO_WritePin(GPIOD, LD3_Pin|LD4_Pin|LD5_Pin|LD6_Pin, GPIO_PIN_RESET);

		// ¿Cual juego de luces debe hacer el micro?
		switch (state) {
			case 0:
				HAL_GPIO_WritePin(GPIOD, LD4_Pin, GPIO_PIN_SET);
				break;
			case 1:
				HAL_GPIO_WritePin(GPIOD, LD3_Pin, GPIO_PIN_SET);
				break;
			case 2:
				HAL_GPIO_WritePin(GPIOD, LD5_Pin, GPIO_PIN_SET);
				break;
			default:
				HAL_GPIO_WritePin(GPIOD, LD6_Pin, GPIO_PIN_SET);
				break;
		}

		// Actualizo al estado siguiente
		state = (state + 1) % 4;
	}
}

// ...
```

# Desafió 5
Conclusiones: Aunque el código en background esta continuamente bloqueado, por el sistema de interrupciones, se deja de ejecutar el background inmediatamente y va a manejar la interrupción con el código del la callback (ISR). Si el código en el forward es grande o hay muchas interrupciones, entonces, el micro no puede ejecutar el código background, por lo que hay que tener cuidado.

#### `main.c`
```C
// ...

int main(void)
{
	// ...

	// Se inicia el timer en modo interrupción
	HAL_TIM_Base_Start_IT(&htim3);

	while (1)
	{
		// El background esta prácticamente todo el rato bloqueado
		HAL_Delay(5000);
	}
}

// ...

// Callback llamada por el micro cuando hay interrupción de los timers
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim) {

	// ¿El timer 3 interrumpió por pasar 500ms?
	if (htim->Instance == TIM3) {
		HAL_GPIO_TogglePin(LD3_GPIO_Port, LD3_Pin);
	}
}

// ...
```

# Desafió 6
Conclusiones: Al escribir código para el micro, hay que tener cuidado con el compilador y utilizar `volatile` si es necesario. Podemos crear nuestra propias "flags", con el cuidado de no estar levantándola continuamente (p.e.j. poner un pressCounter >= 5 en vez de pressCounter == 5). Programar con "flags" propias nos hace trabajar en el background mediante eventos de flags, lo cual es no bloqueante y es exactamente de la forma en la que queremos trabajar en los micros.

#### `main.c`
```C
// ...

// Variable que funciona como flag para indicar si se presiono el botón de usuario
volatile uint8_t hasBeenPressedUserButton = 0;

// ...

int main(void)
{
  // ...

	HAL_TIM_Base_Start_IT(&htim4);

	while (1)
	{
		if (hasBeenPressedUserButton) {
			// Si se presiono el botón, se limpia la flag y se
			// apaga/enciende el led
			hasBeenPressedUserButton = 0;
			HAL_GPIO_TogglePin(LD6_GPIO_Port, LD6_Pin);
		}
	}
}

// ...

// Callback llamada por el micro cuando hay interrupción de los timers
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim) {

	// ¿El timer 4 interrumpió por pasar 10ms?
	if (htim->Instance == TIM4) {
		// Variable estática para saber si el botón se ha presionado durante 50ms
		static uint8_t pressCounter = 0;

		// Se presiono el botón de usuario
		if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET){
			pressCounter++;

			if (pressCounter == 5) {
				// Se utiliza = 5 y no >= 5 para evitar estar
				// levantando la flag y cambiar el estado de forma
				// no deseada por mantener presionado el botón
				hasBeenPressedUserButton = 1;
			}
		} else {
			pressCounter = 0;
		}

	}
}

// ...
```
