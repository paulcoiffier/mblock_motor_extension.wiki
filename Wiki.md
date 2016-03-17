# Extension MBlock contrôle de moteur
Extension pour le contrôle de moteurs avec la shield DK Electronics Arduino pour l'IDE MBlock
<br />
# Installation
Pour l'installer, importer l'extension dans son format zip (dans le dossier <strong>"dist"</strong> -> <strong>"Controlleur moteur.zip"</strong>) depuis le gestionnaire d'extensions MBlock.
<br />
# Utilisation
Pour utiliser l'extension, glissez le bloc "Contrôle moteur" dans votre cinématique et renseignez-y les paramètres : 
- <strong>Moteur</strong> : numéro de l'entrée moteur de la carte (de 1 à 4)
- <strong>état</strong> : 0 = arrêté, 1 = démarré
- <strong>sens</strong> : 0 (avant) ou 1 (arrière)
- <strong>vitesse</strong> : vitesse de rotation du moteur, de 0 à 255.
..te
<br />
>>> def factorial(n):
...     return 1 if n < 2 else n * factorial(n - 1)
... 
<br />
![alt tag](https://github.com/paulcoiffier/mblock_motor_extension/blob/master/screenshot.png)
# Exemple 