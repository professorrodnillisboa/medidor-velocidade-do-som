# 🔊 Medidor da velocidade do som com Arduino

Experimento didático para medir a velocidade do som no ar usando um Arduino e um sensor ultrassônico. Os estudantes medem o tempo que o pulso leva para ir até um anteparo e voltar, e calculam a velocidade a partir da distância medida com uma régua.

## 🎯 Objetivo

Determinar experimentalmente a velocidade do som no ar e comparar o resultado com o valor de referência (cerca de 343 m/s a 20 °C).

## 📐 A física por trás

O sensor emite um pulso ultrassônico, que bate no anteparo e retorna. O Arduino mede o tempo total de ida e volta, então o tempo de um só percurso é metade do valor medido:

$$v = \frac{d}{t/2}$$

onde $d$ é a distância entre o sensor e o anteparo e $t$ é o tempo de ida e volta.

A velocidade do som no ar depende da temperatura. Uma boa aproximação é:

$$v \approx 331 + 0{,}6\,T \quad (\text{m/s, com } T \text{ em °C})$$

Isso permite discutir com a turma por que o valor medido pode diferir do valor de referência.

## 🧰 Materiais

- Arduino UNO (ou compatível)
- Sensor ultrassônico (HC-SR04 ou similar)
- Display LCD 16x2 com módulo I2C (endereço 0x27)
- Jumpers e protoboard
- Régua ou trena
- Um anteparo plano (livro, caixa, parede)

## 🔌 Ligações

| Componente | Pino | Arduino |
|---|---|---|
| Sensor ultrassônico | VCC | 5V |
| Sensor ultrassônico | GND | GND |
| Sensor ultrassônico | Trig | D4 |
| Sensor ultrassônico | Echo | D2 |
| LCD I2C | VCC | 5V |
| LCD I2C | GND | GND |
| LCD I2C | SDA | A4 |
| LCD I2C | SCL | A5 |

## ▶️ Como usar

1. Instale a biblioteca **LiquidCrystal_I2C** na IDE do Arduino.
2. Posicione o anteparo a uma distância conhecida do sensor e meça com a régua.
3. No código, ajuste a linha `distancia = 19;` para a distância medida, em centímetros.
4. Carregue o sketch `MEDIDOR_DE_VELOCIDADE_DO_SOM.ino` na placa.
5. Abra o Monitor Serial (9600 baud) para ver o tempo do pulso, a distância e a velocidade calculada. O LCD mostra o tempo em microssegundos.

## 💡 Sugestões para a aula

- Repetir a medida em várias distâncias e montar um gráfico da distância pela metade do tempo medido (tempo de ida). A inclinação da reta dá a velocidade do som.
- Medir a temperatura da sala e comparar o resultado com a fórmula acima.
- Discutir as fontes de incerteza: medida com a régua, ângulo do anteparo, resolução do tempo medido pelo Arduino.

## 📄 Publicação relacionada

Uma atividade que usa o mesmo tipo de sensor para estudar reflexão sonora foi publicada em: Martins, J. F. T.; Lisbôa, R. S. M. **Aprendizagem de reflexão sonora com Arduino por meio da construção e investigação de um protótipo ultrassônico em ambiente maker.** *Experiências em Ensino de Ciências*, v. 21, n. 1, p. 380-395, 2026.

## 👤 Autor

Prof. Rodnil Lisbôa · [professorrodnil.com.br](https://professorrodnil.com.br)
