// C++ code
//
const int BOTAO = 2;
const int VERMELHO = 10;
const int AMARELO = 9;
const int VERDE = 8;
void setup()
{
  pinMode(VERMELHO, OUTPUT);
  pinMode(VERDE, OUTPUT);
  pinMode(AMARELO, OUTPUT);
  pinMode(BOTAO, INPUT);
}

void loop()
{
  if (digitalRead(BOTAO) == HIGH){
  
  digitalWrite(VERMELHO, LOW);
  digitalWrite(AMARELO, HIGH);
  digitalWrite(VERDE, LOW);
  delay(2000);
    
  digitalWrite(VERMELHO, HIGH);
  digitalWrite(AMARELO, LOW);
  digitalWrite(VERDE, LOW);
  delay(3000);
    
  digitalWrite(VERMELHO, LOW);
  digitalWrite(AMARELO, LOW);
  digitalWrite(VERDE, HIGH);
  delay(3500);  
  }
  
  else {
  digitalWrite(VERMELHO, LOW);
  digitalWrite(AMARELO, LOW);
  digitalWrite(VERDE, HIGH);
  
    
    
  }
}
