# Translation archive

This file holds **non-English source text** from the original distribution and **English equivalents** used in code comments and documentation. The main `readme.md` intentionally omits translation tables.

---

## Original readme: `Leeme.txt` (Spanish, full text)

Verbatim archive of the author’s Spanish readme (file removed from the root folder; content kept here).

```
----------------------------------------------------------------------------
Nombre                   Yuri Sakazaki
Juego de Origen          Art of Fighting 2
Autor                    Ehnyd / <<VRG>>
----------------------------------------------------------------------------
Archivos contenidos en el RAR
SFZ_Yuri.cmd	   ; Comandos
320.cns            ; Constantes principales (Res. 320x240 default)
384.cns            ; Lo mismo, pero ajustado a res. 384x224.
System.cns         ; Golpes, tecnicas, supers, etc...
SFZ_Yuri.def       ; Archivo de definicion
SFZ_Yuri.sff       ; Sprites
SFZ_Yuri.air       ; Animaciones
SFZ_Yuri.snd       ; Audios
Leeme.txt          ; Lo que estas leyendo

----------------------------------------------------------------------------
Paletas de Colores

Paletas/Yuri01.act   ; Default
Paletas/Yuri02.act   ; Original
Paletas/Yuri03.act   ; Original
Paletas/Yuri04.act   ; Original 
Paletas/Yuri05.act   ; Original
Paletas/Yuri06.act   ; Original
Paletas/Yuri07.act   ; Original
Paletas/Yuri08.act   ; Original
Paletas/Yuri09.act   ; Original
Paletas/Yuri10.act   ; Original
Paletas/Yuri11.act   ; Original
Paletas/Yuri12.act   ; Original

----------------------------------------------------------------------------
Version 1.0 (31.12.2022)
Tras haber jugado Street Fighter Zero 3 Double Upper (el de PSP), y tras ver
 y analizar en el mismo a Eagle y Maki (los personajes traidos de CvS2) en
 accion... El personaje en cuestion pasará a ser un hibrido entre Street
 Fighter Zero 3 y Capcom vs SNK 2, asi que por lo mismo...

-Se han agregado sprites faltantes en algunas animaciones y/o states.
-Sistema de Agarres igual a Capcom Fighting Jam.
-Los explods de golpe y defensa, se mantienen a lo SFZ.
-Los efectos de sus tecnicas han sido rediseñados en su totalidad.
-Se ha rediseñado el grupo 5000 en totalidad (Tanto SFF como AIR).
-Se ha reorganizado el archivo AIR.
-Se le ha hecho una correccion al CMD
-Se han agreegado algunos sonidos faltantes en ciertas animaciones.
-Paletas de colores es completamente nuevo.
-Pantallazos de Super Combo Finish son igual que en un personaje de SFZ3.
-Zero Counter.
-KO por defensa (a lo CvS)
-FX de Supers de SFZ.
-Dash hacia adelante (CvS2)
-Dash hacia atras (CvS)
-Guard Break (Mezcla de CvS/SFZ)
-Sistema de recovery (mezcla de KOF y SFZ.)
-Voz en personaje es la de CvS 2.

----------------------------------------------------------------------------
 ¿Yuri Sakazaki en version SFZ? ¿WTF?
  Muy simple. Lo mismo que hice con Haohmaru años atras, pero aplicado al
  personaje en mencion.

 NOTA:
  El personaje viene para funcionar en resolucion 4:3 (320x240). Ahora, si
  vas a usar el personaje en resolucion  16:9 (384x224), en el def, debes
  cambiar el localcoord el cual esta en '320,240' a '384,224', y debes
  utilizar el archivo '384.cns' para un apto funcionamiento

============================================================================
----------------------------------------------------------------------------
                           Lista de Comandos
Simbologia
WS  = Corte Debil
MS  = Corte Medio
HS  = Corte Fuerte
WK  = Patada Debil
MK  = Patada Media
HK  = Patada Fuerte
S   = Cualquier corte
K   = Cualquier patada
2S  = Pulsar 2 botones de Corte
2k  = Pulsar 2 botones de Patada

F   = adelante
B   = atras
D   = abajo
U   = arriba
DF  = Diagonal abajo adelante
DB  = Diagonal abajo atras
QCF = Cuarto de circulo hacia adelante
QCB = Cuarto de circulo hacia atras
DP  = Adelante, abajo, diagonal Abajo-adelante
RDP = Atras, Abajo, Diagonal abajo-atras
HCF = medio circulo hacia adelante
HCB = medio circulo hacia atras
============================================================================
--- Basic Motions ---
F, F                            Dash hacia adelante
B, B                            Dash hacia atras
2S en tierra                    Normal Recovery
2S en el aire                   Air Recovery
[Guard] F + HP+HK               Zero Counter (Consume 1 Stock)

--- Grapple Attacks ---
F+WP+WK				????
B+WP+WK				Silent Nage
[Air]WP+WK			Izuna Otoshi

--- Basic Attacks ---
F+MK				Shiyoku

--- Special Attacks ---
QCF, Golpe			Ko'oken
DP, Golpe			Chou Upper
    <M/S Chou Upper> MP or SP 	    Double Upper
	<SP Double Upper> SP		Triple Upper
QCB, Golpe			Raiouken
RDP, Golpe			Zaifa
HCB, Patada			Hyakuretsu Binta

--- Super Combos ---
F,HCF, Golpe			Haoh Shokouken
QCF, HCB, Patada		Hien Hou'ou Kyakuu
WP,WP,F,WK,SK			Yuri's Demon Rage (Lv3 Only)

Notas: 1.- Cho Upper, solo trabajará la triple Upper si las 2 primeras
           partes del ataque fueron realizadas con SP. Por tal, si usas WP
           para intentar usar la verson Doble, esta no trabajará.
       2:- Zaifa solo puede servir para negar proyectiles. A diferecia de
           otras encarnaciones, esta no refleja proyectiles.

----------------------------------------------------------------------------
============================================================================
----------------------------------------------------------------------------
                              CREDITS

SNK NeoGeo (Actualmente SNKK Playmore), Por crear al personaje.
Capcom, por crear Street Fighter Zero 3
Ses, por crear el MCM (MUGEN Character Maker)
DCelso, por crear el Paletero.
Phantom.of.the.Server, por su Yuri, ya que me sirvio de base.
N64Mario, por su template de chars de SFZ. Me sigue siendo de uso.
M.M.R., Adamskiem y H'h por sus personajes de SFZ.

Y a tí... Por bajar y jugar con este char.
----------------------------------------------------------------------------
                                       Este char fue lanzado el 31/12/2022.
----------------------------------------------------------------------------
                                        F I N   D E L   D O C U M E N T O .
----------------------------------------------------------------------------
============================================================================
```

---

## English summary of `Leeme.txt`

| Topic | English |
|--------|---------|
| Name | Yuri Sakazaki |
| Source game | *Art of Fighting 2* |
| Author | Ehnyd / «VRG» |
| RAR contents | Commands (`SFZ_Yuri.cmd`), constants `320.cns` / `384.cns` by resolution, `SFZ_Yuri.def`, sprites, AIR, SND, readme |
| Palettes | Listed per ACT file (defaults and originals) |
| Version | 1.0 (31 Dec 2022): SFZ3 + CvS2 hybrid; CFJ throws; redesigned FX; new palettes; Zero Counter; guard KO; dashes; Guard Break; mixed recovery; CvS2 voices; etc. |
| Commands | Notation: weak/medium/heavy punch and kick; QCF, QCB, DP, RDP, HCF, HCB; basics, grapples, specials, supers (see readme fight-system section) |
| Credits | SNK, Capcom, tool authors, Phantom.of.the.Server, N64Mario template, other SFZ authors |

---

## Source comment glossary (Spanish / mixed → English)

Used when updating `*.cns`, `*.cmd`, `*.def`, `*.air` comments.

| Original | English |
|----------|---------|
| Archivo CNS/Air para… Rediseñado desde cero por Ehnyd | CNS/AIR file for … — redesigned from scratch by Ehnyd |
| Data principal | Main data |
| Pasos dobles | Double tap (dash) |
| Defensa | Defense |
| Agarres | Throws / grapples |
| Burla / Burlas | Taunt / Taunts |
| Pasos Dobles (cmd) | Double tap |
| cho appa | Chō Upper (Shōryū motion family) |
| houou ken | Kō'ōken (fireball) |
| corregir | Fix / correct |
| Win 1: relax, pose de Dan | Win 1: relaxed, Dan-style pose |
| Win 2; señalar V | Win 2: V-sign |
| Win 3: fail con la ropa | Win 3: wardrobe slip |
| Win 4: pose de dan | Win 4: Dan-style pose |
| señal V con manos | V-sign with hands |
| Fail con ropa | Wardrobe slip |
| como Dan | like Dan |
| Normal 1 (levantarse, pose de pelea) | Normal 1 (stand up, fighting stance) |
| Normal 2 (sentada, saltar levemente, pose de pelea) | Normal 2 (seated, small hop, fighting stance) |
| Normal 3 (similar a 1, pero + larga) | Normal 3 (like 1 but longer) |
| Normal 4 (Medir distancia de enemigo) | Normal 4 (gauge enemy distance) |
| Normal 5 (burla incluida) | Normal 5 (includes taunt) |
| Frontal | Front |
| Reverso | Back |
| Doble Appa | Double Upper |
| Falla por distancia | Whiff (out of range) |
| Bloqueada | Blocked |
| Sucess | Success (typo fix in comments) |
| Sucess (W y M versions) | Success (W and M versions) |
| Disparar Proj | Fire projectile |
| P2, part 2 (Caida) | P2, part 2 (fall) |
| P2, part 3 (En el suelo) | P2, part 3 (on the ground) |
| P2, part 4 (poniendose de pie) | P2, part 4 (getting up) |
| Queda corto | Comes up short |
| Acrobacia en end anim | Acrobatics in end animation |
| Pataditas varias | Various kicks |
| SCF explod Finish | SCF explod finish |
| Winpose Finish Starter | Win pose finish starter |
| Yuri Goku Satsu | Yuri Goku Satsu (super animation label) |
| Carga energia (suelo B/F) | Charge energy (ground, back/forward) |
| Carga energia (destrellos fugaces / brillos que caen) | Charge energy (quick flashes / falling glints) |
| salto y golpe potenciado | Jump and powered-up strike |
| caldo de patadas | Kick barrage |
| Patada final / … antes de ultimo ataque | Final kick / … before last attack |
| Salto para golpe final | Jump for final hit |
| Esencial para que esto funcione | Essential for this to work |
| Win duracion | Win duration |

---

## Encoding notes

Some older comments used legacy encodings (e.g. “señal” shown as `se�alar` in tools). English replacements avoid non-ASCII in source comments where practical.
