**Actividad 5 Módulo 4 Reporte**

**Daniel Ruán Aguilar - A01731921**


Este reporte describe un programa en python, con el que se puede jugar en la raspberry con una animación de 800x600 pixeles, donde el objeto se desplaza a lo largo y ancho de la pantalla de juego, incluye sonido y se usa un icono en el escritorio para su acceso.

**Código de la animación**

Para este programa, se importaron las librerías correspondientes para utilizar sonidos y las imágenes, se creó una función para cargar las imágenes y se crearon clases para los dos objetos del juego, en este caso el fantasma y el pacman. Para sus movimientos se crearon funciones, donde una era para que el fantasma se moviera en todas las direcciones, otra para el movimiento del pacman y otra para rotar el fantasma cuando el pacman lo atrapa.

```Py
import os, pygame
from pygame.locals import *
import random

from pygame import mixer

pygame.mixer.init()
if not pygame.font: print ('Warning, fonts disabled')
if not pygame.mixer: print ('Warning, sound disabled')

main_dir = os.path.split(os.path.abspath(__file__))[0]
data_dir = os.path.join(main_dir, 'C:/Users/danny/Downloads/MOD4_act5/')


#functions to create our resources
def load_image(name, colorkey=None):
    fullname = os.path.join(data_dir, name)
    try:
        image = pygame.image.load(fullname)
    except pygame.error:
        print ('Cannot load image:', fullname)
        raise SystemExit(str(geterror()))
    image = image.convert()
    if colorkey is not None:
        if colorkey is -1:
            colorkey = image.get_at((0,0))
        image.set_colorkey(colorkey, RLEACCEL)
    return image, image.get_rect()

#classes for our game objects
class Pacman(pygame.sprite.Sprite):
    def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite initializer
        self.image, self.rect = load_image('pacman.bmp', -1)
        self.punching = 0

    def update(self):
        pos = pygame.mouse.get_pos()
        self.rect.midtop = pos
        if self.punching:
            self.rect.move_ip(5, 10)

    def punch(self, target):
        if not self.punching:
            self.punching = 1
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)

    def unpunch(self):
        "called to pull the pacman back"
        self.punching = 0


class Ghost(pygame.sprite.Sprite):
    """moves the ghost critter across the screen. it can spin the
       ghost when it is punched."""
    def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite intializer
        self.image, self.rect = load_image('ghost.bmp', -1)
        screen = pygame.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 10
        
        self.move = 9
        self.direccion = random.randrange(5, 10)
        #self.rect.v_aleatoria_y = random.randrange(1, 10)
        self.dizzy = 0

    def update(self):
        "walk or spin, depending on the ghost state"
        if self.dizzy:
            self._spin()
        else:
            self._walk()

    def _walk(self):
        "move the ghost across the screen, and turn at the ends"
        newpos = self.rect.move((self.move, self.direccion))
```
Para realizar que el objeto se mueva por toda la pantalla se utilizó la función Self.top, self.bottom, self.right, self.move, self.left, self. rect. self.area, self.direccion y self.image, dichas funciones se implementaron con condiciones y valores que delimitaban los contornos de la pantalla y de esta manera el objeto rebotara en las esquinas con números random de dirección.

```Py

        if  self.rect.top < self.area.top or \
            self.rect.bottom > self.area.bottom or \
            self.rect.left < self.area.left or \
            self.rect.right > self.area.right:
            self.move = -self.move
            newpos = self.rect.move((self.move, 0))
            self.image = pygame.transform.flip(self.image, 1, 0)
        if self.rect.top < self.area.top:
            self.direccion = random.randrange(5,10)
            newpos = self.rect.move((self.move, self.direccion))
            self.image = pygame.transform.flip(self.image, 1, 0)
        if  self.rect.bottom > self.area.bottom:
            self.direccion = -random.randrange(5,10)
            newpos = self.rect.move((self.move, self.direccion))
            self.image = pygame.transform.flip(self.image, 1, 0)
        
            #move down-up

        self.rect = newpos 

    def _spin(self):
        "spin the pacman"
        center = self.rect.center
        self.dizzy = self.dizzy + 12
        if self.dizzy >= 360:
            self.dizzy = 0
            self.image = self.original
        else:
            rotate = pygame.transform.rotate
            self.image = rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)

    def punched(self):
        "this will cause the ghost to start spinning"
        if not self.dizzy:
            self.dizzy = 1
            self.original = self.image


def main():
    """this function is called when the program starts.
       it initializes everything it needs, then runs in
       a loop until the function returns."""
#Initialize Everything
    pygame.init()
    screen = pygame.display.set_mode((800, 600))
    pygame.display.set_caption('TE2003')
    pygame.mouse.set_visible(0)

#Create The Backgound
    background = pygame.Surface(screen.get_size())
    background = background.convert()
    background.fill((174, 255, 254))

#Put Text On The Background, Centered
    if pygame.font:
        font = pygame.font.Font(None, 36)
        text = font.render("TE2003 Embebidos avanzados", 1, (10, 10, 10))
        textpos = text.get_rect(centerx=background.get_width()/2)
        background.blit(text, textpos)

#Display The Background
    screen.blit(background, (0, 0))
    pygame.display.flip()
```
Se importaron los audios con terminación .wav para preparar los objetos del juego, el pacman y el fantasma.

```Py
#Prepare Game Objects
    clock = pygame.time.Clock()
    whiff_sound = pygame.mixer.Sound('gunshot.wav')
    punch_sound = pygame.mixer.Sound('pacman-dies.wav')
    ghost = Ghost()
    pacman = Pacman()
    allsprites = pygame.sprite.RenderPlain((pacman, ghost))


#Main Loop
    going = True
    while going:
        clock.tick(60)

        #Handle Input Events
        for event in pygame.event.get():
            if event.type == QUIT:
                going = False
            elif event.type == KEYDOWN and event.key == K_ESCAPE:
                going = False
            elif event.type == MOUSEBUTTONDOWN:
                if pacman.punch(ghost):
                    punch_sound.play() #punch
                    ghost.punched()
                else:
                    whiff_sound.play() #miss
            elif event.type == MOUSEBUTTONUP:
                pacman.unpunch()

        allsprites.update()

        #Draw Everything
        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pygame.display.flip()

    pygame.quit()

#Game Over


#this calls the 'main' function when this script is executed
if __name__ == '__main__':
    main()
```

**Código del ícono en el escritorio**

Para mostrar el ícono en el escritorio se implemento el siguiente fragmento de código con la dirección donde se encontraba el programa y los componentes, es decir, las imágenes y sonidos.

```Py
[Desktop Entry]
Name=My Name
Comment=My application which does this
Icon=/home/dafrifre/act_5/icon.bmp
Exec=/home/dafrifre/act_5/MOD4_Act_5.py
Type=Application
Encoding=UTF-8
Terminal=false
```
Se manda a llamar al ejecutar el ícono
```Py
cd ~/dafrifre/act_5/
python MOD4_Act_5.py
```

**Resultados en Raspberry**

Se creó el ícono con una imagen de control de videojuego y se probó en raspbian

![2022-05-30-142659_1920x1080_scrot](https://user-images.githubusercontent.com/93226207/171023290-9190a7af-a836-4095-8743-547e86c36a94.png)
![2022-05-30-142617_1920x1080_scrot](https://user-images.githubusercontent.com/93226207/171023325-94e00e88-6a0a-4a18-b26b-2bc888c65dc2.png)

**Ejecución en video:**

https://drive.google.com/file/d/1Dq45DhED3Peb1bdHDnbsnBJVB6w3hYwx/view?usp=sharing

**Conclusión**

Programar estas funciones e implementar las librerías de esta actividad, me ayudaron a conocer más aplicaciones útiles con el lenguaje de Python, en especial considero que la implementación del ícono en el escritorio es una herramienta útil y práctica.

