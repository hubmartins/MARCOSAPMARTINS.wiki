Para criar um radar sonar usando Arduino e Python, você pode usar o Arduino para capturar os dados do sensor ultrassônico e depois enviar esses dados para um programa Python que faz a visualização. Vamos dividir o projeto em duas partes: o código Arduino e o código Python.

Parte 1: Código Arduino
Use o mesmo código de controle do motor servo e leitura do sensor ultrassônico que mostramos anteriormente. Certifique-se de que o Arduino está enviando os dados de distância e ângulo para a porta serial.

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
    Serial.print(pos);
    Serial.print(",");
    Serial.println(distance);
  }
  for (pos = 180; pos >= 0; pos -= 1) {  // Vai de 180 a 0 graus
    myServo.write(pos);  // Informa ao servo para ir para a posição 'pos'
    delay(50);  // Espera 50ms para o servo mover
    long duration = getDistance();  // Obtém a distância
    int distance = duration * 0.034 / 2;  // Calcula a distância em cm
    Serial.print(pos);
    Serial.print(",");
    Serial.println(distance);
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
Parte 2: Código Python
Vamos escrever um programa em Python para ler os dados da porta serial e plotar um gráfico de radar usando a biblioteca matplotlib.

Instale as bibliotecas necessárias:
sh
Copiar código
pip install pyserial matplotlib
Código Python:
python
Copiar código
import serial
import matplotlib.pyplot as plt
import numpy as np
import time

# Configuração da porta serial
ser = serial.Serial('COM3', 9600)  # Substitua 'COM3' pela porta serial correta

# Configuração da plotagem
plt.ion()
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
line, = ax.plot([], [], 'ro')

def update_plot(angle, distance):
    angle_rad = np.deg2rad(angle)
    line.set_xdata(np.append(line.get_xdata(), angle_rad))
    line.set_ydata(np.append(line.get_ydata(), distance))
    ax.relim()
    ax.autoscale_view()
    fig.canvas.draw()
    fig.canvas.flush_events()

while True:
    try:
        if ser.in_waiting > 0:
            data = ser.readline().decode('utf-8').strip()
            angle, distance = map(int, data.split(','))
            update_plot(angle, distance)
            time.sleep(0.05)  # Atraso para sincronização
    except KeyboardInterrupt:
        print("Programa interrompido")
        break
    except Exception as e:
        print(f"Erro: {e}")
        break

ser.close()
Explicação do Código Python:
Importação de Bibliotecas:

serial: Para comunicação serial com o Arduino.
matplotlib.pyplot: Para plotar o gráfico.
numpy: Para manipulação de arrays.
time: Para atrasos e sincronização.
Configuração da Porta Serial:

Configure a porta serial com a porta correta onde o Arduino está conectado.
Configuração da Plotagem:

Configura uma plotagem polar para o gráfico de radar.
Inicializa uma linha de plotagem vazia.
Função update_plot:

Converte o ângulo para radianos.
Atualiza os dados da linha de plotagem com os novos valores de ângulo e distância.
Ajusta a visualização do gráfico.
Loop Principal:

Lê os dados da porta serial.
Divide os dados em ângulo e distância.
Chama a função update_plot para atualizar o gráfico.
Inclui um atraso para sincronização.
Tratamento de Erros:

O loop principal captura interrupções do teclado (Ctrl+C) para encerrar o programa de forma limpa.
Captura outros erros e exibe uma mensagem de erro.
Com isso, você terá um radar sonar que utiliza o Arduino para capturar os dados e Python para visualizar os dados em tempo real.