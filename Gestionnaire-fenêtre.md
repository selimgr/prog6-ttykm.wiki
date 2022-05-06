## Introduction
Cette page regroupe un ensemble de mini tutoriel sur la gestion des fenêtres.
Vous retrouverez également une description des méthodes etc

Table des matières:
* [Introduction](#Introduction)
  * [Initialisation du gestionnaire](#Initialisation)
  * [Création d'une fenêtre](#Création-dune-fenêtre)
* [Description des méthodes](#Description-des-méthodes)

***

### Initialisation
La classe `FenetreGraphique` correspond au gestionnaire des fenêtres.\
Elle prends en argument dans son constructeur le nom de la fenêtre qui sera affichée par défaut.\
Celle-ci s'initialise ainsi:
```java
FenetreGraphique fg = new FenetreGraphique("fenetre_par_defaut");
```
On y ajoute à ce gestionnaire notre fenêtre souhaitée.
```java
fg.addWindow("fenetre_par_defaut", new MaFenetre());
```
On peut en ajouter **plusieurs**:
```java
fg.addWindow("fenetre2", new UneAutreFenetre());
fg.addWindow("fenetre3", new EncoreUneAutreFenetre());
...
```
La méthode `addWindow()` prends en argument un nom de fenêtre qui servira à la localiser, et une instance de la classe de la fenêtre associée.

Enfin, il n'y à plus qu'à démarrer l'affichage:
```java
SwingUtilities.invokeLater(fg);
```

Votre fenêtre (ici, `fenetre_par_defaut`) devrait s'afficher à l'écran. 
En cas d'erreur, un message sur la sortie d'erreur est affiché tel que `NoSuchWindow` en cas de tentative d'affiche de fenêtre inexistante.

***

### Création d'une fenêtre
Chaque fenêtre est une classe qui hérite de la classe `InterfaceGraphique`, celle-ci contient plusieurs méthodes utiles au dessin des fenêtres mais également à leur gestion.

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;

public class MaFenetre extends InterfaceGraphique {

    public MaFenetre() {
        setWindowTitle("Ma fenêtre"); // Défini le nom de la fenêtre
        setWindowSize(new Dimension(400, 400)); // .. la taille

        // -- Dessin
        this.setLayout(new GridLayout(2, 1));

        JButton monBouton = createButton("Fenêtre suivante");
        monBouton.addMouseListener(new MouseAdapter() {
            @Override
            public void mouseClicked(MouseEvent e) {
                super.mouseClicked(e);
                // "Communication" avec la fenetre2, appel de maFonction()
                // Penser à "caster" afin d'obtenir les bonnes références
                ((UneAutreFenetre) getFg().getWindow("fenetre2")).maFonction();

                // Passe à la fenêtre "fenetre2"
                getFg().setCurrentWindow("fenetre2");
            }
        });

        JButton boutonExit = createButton("Sortir");
        boutonExit.addMouseListener(new MouseAdapter() {
            @Override
            public void mouseClicked(MouseEvent e) {
                super.mouseClicked(e);
                // Quitte la fenêtre (l'application)
                getFg().close();
            }
        });

        this.add(monBouton);
        this.add(boutonExit);
    }

    @Override
    public void onSwitch() {
        super.onSwitch();

        JOptionPane.showMessageDialog(null, "Bonjour!");
    }
}
```
Cette fenêtre est intitulée `Ma fenêtre`, de taille `400x400px` et comporte 2 boutons: `monBouton` et `boutonExit`.

Le premier bouton affiche la fenêtre `fenetre2` lors qu'on clique dessus grâce à la méthode `setCurrentWindow()` depuis `getFg()`, qui récupère l'instance du gestionnaire des fenêtres.\
Avant de l'afficher, elle appelle la fonction `maFonction()` depuis `fenetre2`.

Le deuxième quitte la fenêtre (donc l'application)

Également, lorsque cette fenêtre est affichée (__uniquement__ en cas de passage d'une fenêtre à celle-ci), elle affiche une alerte `Bonjour!`
Voir les méthodes décrites en bas de page pour plus d'informations.

***

## Description des méthodes
Classe **`FenetreGraphique`**

**FenetreGraphique(String)**\
Initialise le gestionnaire, prends en argument le nom de la fenêtre à afficher par défaut.
> `NoWindowSpecified` | `NoSuchWindow` en cas d'erreur

**addWindow(String, InterfaceGraphique)**\
Ajoute une fenêtre au gestionnaire, prends en argument le nom et l'instance de la fenêtre

**setCurrentWindow(String)**\
Affiche la fenêtre donnée en argument
> `NoSuchWindow` en cas d'erreur de fenêtre inexistante

**getWindow(String)**\
Récupères l'instance de la fenêtre donnée en argument

**resetWindow(String)**\
Réinitialise la fenêtre donnée en argument
> `Exception` en cas d'erreur, traiter avec try/catch()

**close()**\
Ferme la fenêtre (`JFrame`), soit l'application

---- 
Classe **`InterfaceGraphique`**

**windowSize** (*inaccessible*)\
Taille de la fenêtre (par défaut: 500x500px)
> Type: Dimension, voir getters/setters

**onSwitch()**\
Méthode "évènement" appelé lors de l'affichage du menu
> Par défaut: Ø
```java
..
// Lors du passage à fenetre2, la fonction onSwitch() de fenetre2 sera appelée
getFg().setCurrentWindow("fenetre2");
..
```

**createButton|createText(String)**\
Création d'un bouton | zone de texte
> Retourne `JButton` | `JTextField`

**setWindowTitle(String)**\
Défini le nom de la fenêtre

**setWindowSize(Dimension)**\
Défini la taille de la fenêtre

**setFg(FenetreGraphique)**\
Lie la fenêtre au gestionnaire (**inutile** d'y toucher)

**getWindowTitle() | getWindowSize() | getFg() | getFrame()**\
Getters pour le titre de la fenêtre, taille, gestionnaire ou encore composante fenêtre (JFrame)
> Retourne `String` | `Dimension` | `FenetreGraphique` | `JFrame`



