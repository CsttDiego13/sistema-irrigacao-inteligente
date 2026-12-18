# Sistema de Irrigação Inteligente

Projeto de Sistemas Embarcados feito em equipe na UVA (set–out/2026).

Um ESP32 lê a umidade do solo, a temperatura/umidade do ar (DHT11) e a luz (LDR). Se o solo tiver seco, ele liga a bomba d'água sozinho. Tem um dashboard web que o próprio ESP32 serve pelo Wi-Fi pra acompanhar os sensores em tempo real.

Código em C/C++ na Arduino IDE: `codigo_estufa_V6.ino` (trocar a senha da rede no começo do arquivo).
