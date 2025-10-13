

### 🧩 Explicação das funções principais
Função Descrição moverfrente() Faz o robô andar para frente acionando os dois motores no mesmo sentido. moverRe() Faz o robô andar para trás invertendo a rotação dos motores. girarEsquerda() Gira o robô para a esquerda, acionando os motores em sentidos opostos. girarDireita() Gira o robô para a direita, acionando os motores em sentidos opostos. parar() Desliga os motores, interrompendo o movimento.

### ⚙️ Código completo (Arduino IDE)
📄 Copie e cole o código abaixo no Arduino IDE, selecione sua placa Arduino UNO e faça o upload.

#include <DistanceSensor.h>

constexpr int TrigPin = 2;
constexpr int EchoPin = 3;
DistanceSensor<TrigPin, EchoPin> sensor;

void setup() {
  // Motor 1
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  // Motor 2
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);
  // Inicialização do sensor HC-SR04
  sensor.begin();
  Serial.begin(9600);
}

void loop() {
  moverfrente();
  delay(4000);
  
  moverRe();
  delay(4000);
  
  girarEsquerda();
  delay(4000);
  
  girarDireita();
  delay(4000);
}

// Funções do robô
void moverfrente() {
  // Motor 1
  analogWrite(5, 230);   
  digitalWrite(6, LOW);  
  // Motor 2
  analogWrite(9, 230);
  digitalWrite(10, LOW);
}

void parar() {
  digitalWrite(5, LOW);   
  digitalWrite(6, LOW);  
  digitalWrite(9, LOW);
  digitalWrite(10, LOW);
} 

void moverRe() {
  analogWrite(6, 230);   
  digitalWrite(5, LOW);  
  analogWrite(10, 230);
  digitalWrite(9, LOW);
}

void girarEsquerda() {
  analogWrite(6, 230);
  digitalWrite(5, LOW);
  analogWrite(9, 230);
  digitalWrite(10, LOW);
}

void girarDireita() {
  analogWrite(5, 230);
  digitalWrite(6, LOW);
  analogWrite(10, 230);
  digitalWrite(9, LOW);
}


