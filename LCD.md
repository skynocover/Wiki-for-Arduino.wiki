# LCD

## 軟體

> 1602A I2C

### 宣告

```c
#include <LiquidCrystal_I2C.h>
#include <Wire.h> //I2C 協議

LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE); // 設定 LCD I2C 位址
/*
驅動程式和I2C的位址可能不同，常見的位址有0x27, 0x38和0x3F
*/
```

- 函式庫下載  
[NewLiquidCrystal](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/)  
[Adafruit LiquidCrystal](https://github.com/adafruit/Adafruit_LiquidCrystal)

### setup

```c
lcd.begin(16, 2); // 初始化 LCD，一行 16 的字元，共 2 行，預設開啟背光
```

### loop

```c
lcd.backlight(); lcd.noBacklight(); // 開啟背光 關閉背光
lcd.print(key); //印出原始數據
lcd.write(key); //ascii(key) 對應的符號 ascii(33)=>!
lcd.clear(); //清除
lcd.blink() lcd.noBlink() //可用來控制游標的顯示方式要不要閃爍
lcd.cursor() and noCursor() //用來控制要不要顯示游標
lcd.setCursor(x,y); //控制游標位置
lcd.setCursor(0, 1);  // 切換到第2行
lcd.scrollDisplayLeft()  lcd.scrollDisplayRight()  //控制往左或是往右捲動一格
lcd.autoscroll()  lcd.noAutoscroll() //控制要不要自動捲
```

## 硬體

- GND 接地
- VCC 5V電源
- SDA 訊號傳輸 接至A4
- SCL 時脈傳輸 接至A5
