## Montagem dos cabos via Tinkercad

<img width="829" height="506" alt="image" src="https://github.com/user-attachments/assets/094f3963-979b-45ec-acd4-6e528a40a5d6" />

**********************************************************
### Pinout L293D — números de pinos 
Pin 1 — EN1 (habilita OUT1+OUT2)

Pin 2 — IN1

Pin 3 — OUT1

Pin 4 — GND

Pin 5 — GND

Pin 6 — OUT2

Pin 7 — IN2

Pin 8 — Vmotor (+9V)

Pin 9 — EN2 (habilita OUT3+OUT4)

Pin10 — IN3

Pin11 — OUT3

Pin12 — GND

Pin13 — GND

Pin14 — OUT4

Pin15 — IN4

Pin16 — Vlogic (5V)

<img width="1232" height="1296" alt="500296459-ebf2c6b1-7383-4a02-b47b-b404fe37a847" src="https://github.com/user-attachments/assets/c8973799-29da-458b-88f2-5283329114df" />

**********************************************
# Guia para montar o nosso robô
## 🔌 Montagem do Hardware — Robô Autônomo com Arduino UNO e L293D

Este guia mostra o passo a passo para montar o circuito do robô autônomo com Arduino UNO, ponte H L293D, motores DC e o sensor ultrassônico HC-SR04.

**********************************************
## 🧩 Componentes Utilizados

Componente | Quantidade | Função
-- | -- | --
Arduino UNO | 1 | Unidade de controle principal
Sensor Ultrassônico HC-SR04 | 1 | Medição de distância
Ponte H L293D | 1 | Controle de rotação dos motores DC
Motores DC 3–9V | 2 | Movimentação do robô
Protoboard | 1 | Conexão dos componentes
Bateria 9V | 1 | Alimentação dos motores
Jumpers (macho-macho) | ~20 | Fios de ligação

*************************************************
## ⚙️ Conexões do Circuito
### 🟦 Conexões do L293D

Pino L293D | Função | Conexão
-- | -- | --
1 (EN1,2) | Habilita saídas 1 e 2 | 5V (Arduino)
2 (IN1) | Entrada Motor A | Pino 5 (Arduino)
3 (OUT1) | Saída Motor A | Motor A (fio 1)
4, 5 | Terra | GND (Arduino)
6 (OUT2) | Saída Motor A | Motor A (fio 2)
7 (IN2) | Entrada Motor A | Pino 6 (Arduino)
8 | Alimentação motores | +9V (da bateria)
9 (EN3,4) | Habilita saídas 3 e 4 | 5V (Arduino)
10 (IN3) | Entrada Motor B | Pino 9 (Arduino)
11 (OUT3) | Saída Motor B | Motor B (fio 1)
12, 13 | Terra | GND (Arduino)
14 (OUT4) | Saída Motor B | Motor B (fio 2)
15 (IN4) | Entrada Motor B | Pino 10 (Arduino)
16 | Alimentação lógica | 5V (Arduino)

*************************************************
## 🟨 Conexões do Sensor HC-SR04

Pino HC-SR04 | Conexão Arduino
-- | --
VCC | 5V
GND | GND
TRIG | D2
ECHO | D3

*************************************************
## 🟥 Conexões de Alimentação

Fonte | Destino
-- | --
Bateria 9V (+) | Pino 8 do L293D
Bateria 9V (–) | GND comum (Arduino e L293D)
Arduino 5V | Pinos 1, 9 e 16 do L293D
Arduino GND | GND da protoboard e sensor

