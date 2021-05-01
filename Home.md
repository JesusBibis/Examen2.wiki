Instituto Tecnológico y de Estudios Superiores de Monterrey
 
Arquitectura de computadoras
 
Profesor: Dr. Emmanuel Torres Rios
 
Examen 2
Practico 
 
Raymundo Ortiz Salazar A01731327
Jesús Flores Bibiano A01327143
Juvenal Rafael Mercado Cano A01730700

Introducción
En este examen vamos a trabajar con la comunicación I2C, para lograr esto estaremos desarrollando el uso de comando que funcionen tanto como para mandar información como para recibir esta misma desde los demás dispositivos conectados. A su vez vamos a presentar nuestros resultados a través de una oled que muestre el proceso que se tuvo que realizar para llegar a su conclusión. 
 
Actividad 
Desarrollar un programa en Raspberry que permita realizar la siguiente tarea:

1. Escribir 20 diferentes datos en las 10 primeras localidades de memoria de una 24LC256. Los datos serán ingresado por el usuario a través de la terminal. Los datos los vamos a etiquetar del 1 al 20 y se realizarán las siguientes operaciones.

     a. Las localidades pares se suman y se almacena el resultado en la localidad 21

     b. Las localidades nones se restan y se almacena el resultado en la localidad 22

     c. Las localidades que son número primo se multiplican y se almacenan en la localidad 23

     d. Las localidades que son múltiplo de 3 se eleva cada valor al cuadrado y se suman y se almacena en la localidad 24

2. Al finalizar las operaciones, se muestran los datos usados en cada operación y el resultado de la misma en una pantalla OLED

3. Después de mostrar los resultados en la pantalla OLED se permite al usuario escribir en las localidades 21 a 24 con los valores que decida.

4. Se toma el resultado de la suma de las localidades pares y se suman los valores recién agregados a las localidades 21 a 24. Se imprime el resultado en la pantalla OLED

5. Finaliza el programa

Código
import smbus
import time
import Adafruit_GPIO.SPI as SPI
import Adafruit_SSD1306

from PIL import Image
from PIL import ImageDraw
from PIL import ImageFont

import subprocess

# Raspberry Pi pin configuration:
RST = None     # on the PiOLED this pin isnt used


# 128x64 display with hardware I2C:
disp = Adafruit_SSD1306.SSD1306_128_64(rst=RST)

# Initialize library.
disp.begin()

# Clear display.
disp.clear()
disp.display()

# Create blank image for drawing.
# Make sure to create image with mode '1' for 1-bit color.
width = disp.width
height = disp.height
image = Image.new('1', (width, height))

# Get drawing object to draw on image.
draw = ImageDraw.Draw(image)

# Draw a black filled box to clear the image.
draw.rectangle((0,0,width,height), outline=0, fill=0)

# Draw some shapes.
# First define some constants to allow easy resizing of shapes.
padding = -2
top = padding
bottom = height-padding
# Move left to right keeping track of the current x position for drawing shapes.
x = 0

# Load default font.
font = ImageFont.load_default()


# Draw a black filled box to clear the image. 
draw.rectangle((0,0,width,height), outline=0, fill=0)
            
bus = smbus.SMBus(1)
address = 0x50
regmsbyte = 0x00
reglsbyte = 0x00

nArr= ['0','2','3','1','5','6','7','8','9', '3', '6','4','5','7','8','2','8','4','9','2','8']
arre = []
def StoB(val):
    Val = []
    Val.append(reglsbyte)
    for c in val:
        Val.append(ord(c))
    Val.append(64)
    return Val

def addition():
    i=1 
    suma_pares = 0
    while i < 21 :
        suma_pares = suma_pares + int(nArr[i])
        i = i + 2
    return suma_pares

def subtract():
    i=2 
    resta_nones = 0
    while i < 21 :
        resta_nones = resta_nones - int(nArr[i])
        i = i + 2
    return resta_nones

def nPrimos():
    multi = 1
    primos = [2,3,5,7,11,13,17,19]
    for i in primos:
        multi = multi* int(nArr[i]) 
    return multi

def multitres():
    cuadrado = 0
    mtres = [3,6,9,12,15,18]
    for i in mtres:
        cuadrado = cuadrado+(int(nArr[i])*int(nArr[i])) 
    return cuadrado

#Almacenamos los datos
xx = StoB(nArr)
print (xx)
bus.write_i2c_block_data(address,regmsbyte,xx) 
time.sleep(0.5)
bus.write_i2c_block_data(address,regmsbyte,[reglsbyte])

print(addition())
# Write two lines of text.
draw.text((x, top),       "Suma pares: "+ str(addition()),  font=font, fill=255)
draw.text((x, top+8),str(nArr[1])+"+"+str(nArr[3])+"+"+str(nArr[5])+"+"+str(nArr[7])+"+"+str(nArr[9])+"+"+str(nArr[11])+"+"+str(nArr[13])+"+"+str(nArr[15])+"+"+str(nArr[17])+"+"+str(nArr[19]), font=font, fill=255)



print(subtract())
# Write two lines of text.
draw.text((x, top+16),       "Resta nones: "+ str(subtract()),  font=font, fill=255)
draw.text((x, top+24),str(nArr[2])+"+"+str(nArr[4])+"+"+str(nArr[6])+"+"+str(nArr[8])+"+"+str(nArr[10])+"+"+str(nArr[12])+"+"+str(nArr[14])+"+"+str(nArr[16])+"+"+str(nArr[18])+"+"+str(nArr[20]), font=font, fill=255)

print(nPrimos())
# Write two lines of text.
draw.text((x, top+32),       "Multi primos: "+ str(nPrimos()),  font=font, fill=255)
draw.text((x, top+40),str(nArr[2])+"+"+str(nArr[3])+"+"+str(nArr[5])+"+"+str(nArr[7])+"+"+str(nArr[11])+"+"+str(nArr[13])+"+"+str(nArr[17])+"+"+str(nArr[19]), font=font, fill=255)


print(multitres())
# Write two lines of text.
draw.text((x, top+48),       "Multi tres: "+ str(multitres()),  font=font, fill=255)
draw.text((x, top+56),str(nArr[3])+"+"+str(nArr[6])+"+"+str(nArr[9])+"+"+str(nArr[12])+"+"+str(nArr[15])+"+"+str(nArr[18]), font=font, fill=255)

# Display image.
disp.image(image)
disp.display()
time.sleep(.1)

for i  in range(21,25):
    mensaje = input('Valor '+ str(i)+': ')
    arre.append(str(mensaje))
# Draw a black filled box to clear the image. 
disp.clear()
disp.display()

image2 = Image.new('1', (width, height))

# Get drawing object to draw on image.
draw2 = ImageDraw.Draw(image2)

# Draw a black filled box to clear the image.
draw2.rectangle((0,0,width,height), outline=0, fill=0)

# Draw some shapes.
# First define some constants to allow easy resizing of shapes.
padding = -2
top = padding
bottom = height-padding
# Move left to right keeping track of the current x position for drawing shapes.
x = 0

# Load default font.
font = ImageFont.load_default()


# Draw a black filled box to clear the image. 
draw2.rectangle((0,0,width,height), outline=0, fill=0)

# Write two lines of text.
draw2.text((x, top),       "Suma final",  font=font, fill=255)
draw2.text((x, top+8),     str(addition())+ "+" + str(arre[0])+"+" + str(arre[1])+"+" + str(arre[2])+"+" + str(arre[3]), font=font, fill=255)




def additionf():
    res = addition()
    for i in range(4):
        res = res+int(arre[i])
    return res
print(additionf())
draw2.text((x, top+16),str(additionf()), font=font, fill=255)
# Display image.
disp.image(image2)
disp.display()
time.sleep(.1)

Enlace al video


Conclusión
El protocolo I2C es un medio para establecer una conexión y comunicación entre diversos positivos, necesita de conexión de  Voltaje y Tierra para establecer los rangos para determinar altos y bajos en la comunicación, SDA  es el canal por donde se transmitirá la información de los mensajes y finalmente SCL es el reloj que establecerá la correcta entronización entre maestro y esclavo para la transmisión de mensajes. Gracias a estos protocolos pudimos  establecer comunicación entre la memoria eeprom, la pantalla OLED y la raspberry. Para establecer el proceso nos ayudamos con las librerías de python que nos facilitaron por medio de sus funciones crear este proyecto.
 

