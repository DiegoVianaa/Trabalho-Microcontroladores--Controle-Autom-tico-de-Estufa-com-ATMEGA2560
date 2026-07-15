#include <LiquidCrystal.h>
#include <DHT.h>

//================================================
// LCD
// RS, E, D4, D5, D6, D7
//================================================
LiquidCrystal lcd(7, 6, 5, 4, 10, 9);

//================================================
// DHT11
//================================================
#define DHTPIN 2
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

//================================================
// Sensores
//================================================
#define PINO_SOLO A0
#define PINO_LDR  A1

//================================================
// Relés (ativos em HIGH)
//================================================
#define RELE_BOMBA 8
#define RELE_VENT 3
#define RELE_LUZ 11

//================================================
// Limites
//================================================
const int LIMITE_SOLO = 40;
const int LIMITE_LUZ = 40;
const float LIMITE_TEMP = 30.0;

void setup()
{
  lcd.begin(16,2);
  dht.begin();

  pinMode(RELE_BOMBA,OUTPUT);
  pinMode(RELE_VENT,OUTPUT);
  pinMode(RELE_LUZ,OUTPUT);

  digitalWrite(RELE_BOMBA,LOW);
  digitalWrite(RELE_VENT,LOW);
  digitalWrite(RELE_LUZ,LOW);

  lcd.clear();
  lcd.setCursor(0,0);
  lcd.print("Inicializando");
  delay(1500);
  lcd.clear();
}

void loop()
{
  //============================
  // Leitura dos sensores
  //============================

  float temperatura = dht.readTemperature();
  float umidadeAr = dht.readHumidity();

  int leituraSolo = analogRead(PINO_SOLO);
  int leituraLdr = analogRead(PINO_LDR);

  if(isnan(temperatura)) temperatura = 0;
  if(isnan(umidadeAr)) umidadeAr = 0;

  //================================================
  // Conversões
  //================================================

  // Solo
  int umidadeSolo = map(leituraSolo,0,1023,0,100);

  // Luz
  int luminosidade = map(leituraLdr,0,1023,0,100);

  umidadeSolo = constrain(umidadeSolo,0,100);
  luminosidade = constrain(luminosidade,0,100);

  //================================================
  // Controle da bomba
  //================================================

  if(umidadeSolo < LIMITE_SOLO)
    digitalWrite(RELE_BOMBA,HIGH);
  else
    digitalWrite(RELE_BOMBA,LOW);

  //================================================
  // Controle do ventilador
  //================================================

  if(temperatura > LIMITE_TEMP)
    digitalWrite(RELE_VENT,HIGH);
  else
    digitalWrite(RELE_VENT,LOW);

  //================================================
  // Controle da luz
  //================================================

  if(luminosidade < LIMITE_LUZ)
    digitalWrite(RELE_LUZ,HIGH);
  else
    digitalWrite(RELE_LUZ,LOW);

  //================================================
  // LCD
  //================================================

  lcd.setCursor(0,0);
  lcd.print("                ");

  lcd.setCursor(0,0);
  lcd.print("Temp:");
  lcd.print((int)temperatura);
  lcd.print((char)223);

  lcd.print(" UA:");
  lcd.print((int)umidadeAr);

  lcd.setCursor(0,1);
  lcd.print("                ");

  lcd.setCursor(0,1);
  lcd.print("US:");
  lcd.print(umidadeSolo);
  lcd.print("% ");

  lcd.print("L:");
  lcd.print(luminosidade);
  lcd.print("%");

  delay(500);
}
