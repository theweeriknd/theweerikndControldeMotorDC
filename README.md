ControldeMotorDC

🤖 Control Remoto de Motor con Raspberry Pi Pico W

Este proyecto es un ejemplo práctico de cómo usar una Raspberry Pi Pico W para controlar de forma inalámbrica la velocidad y dirección de un motor de corriente continua (DC). La Pico W crea su propia red Wi-Fi y aloja un servidor web minimalista con una interfaz de control simple, accesible desde cualquier navegador.

Características
Control Inalámbrico: Gestiona un motor a través de una conexión Wi-Fi.

Modo de Red AP: La Pico W actúa como un punto de acceso, lo que permite la conexión directa de otros dispositivos sin necesidad de un router externo.

Interfaz de Usuario Web: Accede a una página web simple y ligera con botones para controlar la dirección y un deslizador para ajustar la velocidad.

Control de Velocidad PWM: Utiliza la Modulación por Ancho de Pulsos (PWM) para un control preciso de la velocidad del motor.

Hardware Necesario
Raspberry Pi Pico W 🔌

Motor DC ⚙️

Puente H L9110S (o similar, como el L298N)

Fuente de alimentación externa para el motor (el motor consume más energía de la que la Pico W puede suministrar por sí sola).

Cables de conexión (jumpers)

Esquema de Conexiones
Conecta los componentes como se muestra en este diagrama. El código está configurado para usar los pines GPIO0 y GPIO1 de la Raspberry Pi Pico para controlar el puente H L9110S.

Pico GPIO0 → A-IA del L9110S

Pico GPIO1 → A-IB del L9110S

Pico GND → GND del L9110S

Pico VSYS (o VBUS) → VCC del L9110S (dependiendo del voltaje de tu motor, esta conexión puede necesitar una fuente de alimentación separada).

L9110S MOTOR A → Terminales del motor DC.

⚠️ Advertencia: Asegúrate de que el voltaje de tu motor no exceda el límite del puente H y que uses una fuente de alimentación separada si tu motor requiere más de 5V o un alto amperaje.

Instalación y Uso
Instala MicroPython: Flashea el firmware de MicroPython en tu Raspberry Pi Pico W. Puedes usar herramientas como el IDE de Thonny para este paso.

Carga el Código: Copia el archivo main.py (el código proporcionado) en tu Raspberry Pi Pico W. Si usas Thonny, simplemente guarda el archivo en el dispositivo.

Conéctate a la Red Wi-Fi: Una vez que la Pico W se inicie, creará una red Wi-Fi con el nombre PicoW_Motor y la contraseña 12345678. Conecta tu teléfono o computadora a esta red.

Accede a la Interfaz: Abre un navegador web en tu dispositivo conectado y navega a la dirección IP que se muestra en la terminal de Thonny (normalmente http://192.168.4.1).

¡Controla el Motor! Usa los botones para cambiar la dirección y el deslizador para ajustar la velocidad del motor.
