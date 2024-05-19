Welcome to the MARCOSAPMARTINS wiki!

Para criar um radar sonar usando um Arduino Uno R3 e um motor servo, você precisará dos seguintes componentes:

Arduino Uno R3
Sensor Ultrassônico HC-SR04
Motor Servo (como SG90)
Protoboard e fios jumper
Computador com a IDE do Arduino instalada
Aqui estão os passos detalhados para configurar e programar o seu radar sonar:

1. Montagem do Circuito
Componentes e Conexões:
Sensor Ultrassônico HC-SR04:

VCC: 5V do Arduino
GND: GND do Arduino
Trig: Pino digital 9 do Arduino
Echo: Pino digital 10 do Arduino
Motor Servo:

VCC: 5V do Arduino
GND: GND do Arduino
Sinal: Pino digital 11 do Arduino
Diagrama de Conexão:
Conecte o VCC do sensor ultrassônico e do motor servo ao 5V do Arduino.
Conecte o GND do sensor ultrassônico e do motor servo ao GND do Arduino.
Conecte o pino Trig do sensor ultrassônico ao pino digital 9 do Arduino.
Conecte o pino Echo do sensor ultrassônico ao pino digital 10 do Arduino.
Conecte o pino de sinal do motor servo ao pino digital 11 do Arduino.
2. Código do Arduino
Aqui está um código de exemplo para controlar o motor servo e ler os dados do sensor ultrassônico:

cpp
Copiar código
#include <Servo.h>

Servo myServo;  // Cria um objeto Servo

const int trigPin = 9;
const int echoPin = 10;
int pos = 0;  // Variável para armazenar a posição do servo

void setup() {
  Serial.begin(9600);  // Inicia a comunicação serial
  myServo.attach(11);  // Anexa o servo ao pino digital 11
  pinMode(trigPin, OUTPUT);  // Define o pino Trig como saída
  pinMode(echoPin, INPUT);   // Define o pino Echo como entrada
}

void loop() {
  for (pos = 0; pos <= 180; pos += 1) {  // Vai de 0 a 180 graus
    myServo.write(pos);  // Informa ao servo para ir para a posição 'pos'
    delay(50);  // Espera 50ms para o servo mover
    long duration = getDistance();  // Obtém a distância
    int distance = duration * 0.034 / 2;  // Calcula a distância em cm
    Serial.print("Angle: ");
    Serial.print(pos);
    Serial.print("°, Distance: ");
    Serial.print(distance);
    Serial.println(" cm");
  }
  for (pos = 180; pos >= 0; pos -= 1) {  // Vai de 180 a 0 graus
    myServo.write(pos);  // Informa ao servo para ir para a posição 'pos'
    delay(50);  // Espera 50ms para o servo mover
    long duration = getDistance();  // Obtém a distância
    int distance = duration * 0.034 / 2;  // Calcula a distância em cm
    Serial.print("Angle: ");
    Serial.print(pos);
    Serial.print("°, Distance: ");
    Serial.print(distance);
    Serial.println(" cm");
  }
}

long getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  long duration = pulseIn(echoPin, HIGH);
  return duration;
}
Explicação do Código:
Inclusão de Biblioteca: Inclui a biblioteca Servo.h para controlar o motor servo.
Definição de Pinos: Define os pinos para o sensor ultrassônico.
Configuração: Inicializa a comunicação serial e configura os pinos Trig e Echo. Também anexa o servo ao pino digital 11.
Loop Principal:
O servo se move de 0 a 180 graus e de volta a 0 graus.
Para cada posição do servo, o programa mede a distância usando o sensor ultrassônico.
Os dados (ângulo e distância) são enviados para o Serial Monitor.
Função getDistance(): Envia um pulso ultrassônico e mede o tempo até o retorno do eco, que é usado para calcular a distância.
3. Visualização
Para visualizar os dados, abra o Serial Monitor na IDE do Arduino (Ferramentas -> Monitor Serial) e configure a taxa de transmissão para 9600 baud. Você verá os ângulos e as respectivas distâncias detectadas pelo sensor ultrassônico.

Este projeto básico pode ser expandido para criar uma visualização gráfica dos dados em tempo real, utilizando softwares como Processing ou outras ferramentas de visualização.

Observações:
Certifique-se de que o motor servo esteja devidamente alimentado. Caso o servo exija mais corrente, uma fonte de alimentação externa pode ser necessária.
Ajuste o delay conforme necessário para garantir leituras precisas sem sobrecarregar o sistema.
Com este guia, você deverá ser capaz de construir um radar sonar básico usando um Arduino Uno e um motor servo.
