#include <Wire.h> 
#include <LiquidCrystal_I2C.h>

#define pino_rele 7 
#define sensor1 8 
#define sensor2 9 

// Caracteres customizados para o LCD (Corrigido para o padrão Arduino)
uint8_t letra_C[8]       = {0x0, 0xE,  0x11, 0x11, 0x11, 0x11, 0x0,  0x0}; 
uint8_t letra_M[8]       = {0x0, 0x1F, 0x2,  0x4,  0x2,  0x1F, 0x0,  0x0}; 
uint8_t letra_v[8]       = {0x0, 0x7,  0x8,  0x10, 0x8,  0x7,  0x0,  0x0}; 
uint8_t caracter_nivel[8] = {0x0, 0x1F, 0x1F, 0x1F, 0x1F, 0x1F, 0x1F, 0x0}; 

// Configuração do display I2C (Endereço 0x3B, 16 colunas, 2 linhas)
LiquidCrystal_I2C lcd(0x3B, 16, 2); 
int nivel_anterior = -1; 

void setup() {
  Serial.begin(9600); 
  
  lcd.init(); 
  lcd.backlight(); 
  
  lcd.createChar(0, letra_C); 
  lcd.createChar(1, letra_M); 
  lcd.createChar(2, letra_v); 
  lcd.createChar(3, caracter_nivel); 
  
  pinMode(pino_rele, OUTPUT); 
  pinMode(sensor1, INPUT_PULLUP); 
  pinMode(sensor2, INPUT_PULLUP); 
  
  lcd.setCursor(15, 0); lcd.write(uint8_t(0)); 
  lcd.setCursor(8, 0);  lcd.write(uint8_t(1)); 
  lcd.setCursor(0, 0);  lcd.write(uint8_t(2)); 
  
  Serial.println("Monitoracao de Caixa Dagua Inicializada."); 
}

void loop() {
  // Mantido o 'int' obrigatoriamente dentro do loop
  int valor_s1 = digitalRead(sensor1); 
  int valor_s2 = digitalRead(sensor2); 
  
  Serial.print("S1: "); Serial.print(valor_s1); 
  Serial.print(" | S2: "); Serial.println(valor_s2); 
  
  if (valor_s1 == 0 && valor_s2 == 0) { 
    mostra_nivel(15); 
    digitalWrite(pino_rele, HIGH); 
  } 
  else if (valor_s1 == 1 && valor_s2 == 0) { 
    mostra_nivel(11); 
  } 
  else if (valor_s1 == 1 && valor_s2 == 1) { 
    mostra_nivel(0); 
    digitalWrite(pino_rele, LOW); 
  } 
  
  delay(100); 
}

void mostra_nivel(int nivel) {
  if (nivel != nivel_anterior) { 
    lcd.setCursor(0, 1);
    lcd.print("                "); 
    
    if (nivel > 0) {
      for (int i = 0; i <= nivel; i++) { 
        lcd.setCursor(i, 1); 
        lcd.write(uint8_t(3)); 
      }
    } 
    nivel_anterior = nivel; 
  } 
}
