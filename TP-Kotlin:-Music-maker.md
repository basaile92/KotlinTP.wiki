![Mozart](https://d1bq5g7z9i92ue.cloudfront.net/pictures/12/44/124442/Mozart-Piano-Sonatas-01.jpg)

# TP Kotlin: Music Maker


## Court Setup

Avant tout: Si vous avez un dossier `~/.android` je vous invite à le supprimer :)

1. Lancer l'installateur qui aura pour objectif de télécharger les packets Androids et de créer l'émulateur qui va bien
```
/home/m2iagl/svirchevsky/public/checkAndroid
```
_Un utilitaire est la pour vous aider à libérer de l'espace en cas de pépin: `/home/m2iagl/svirchevsky/public/cleanSpace`_

2. Lancez Android Studio 3.0 sur votre machine.
3. Suivez les instructions du wizard en sélectionnant "standard"
4. Cliquez sur Checkout from Version Control et sélectionnez Git. (ou passer par un terminal avec git clone)
5. Ajoutez: https://github.com/basaile92/KotlinTP.git dans Git repository URL. (et dans ce cas vous "importer un projet" avec gradle)
6. Vous êtes prêt pour le TP!

Pour tester régulièrement votre projet, appuyez sur l'icone "Run" dans Android Studio et sélectionner l'émulateur créé.
![Run](https://1.bp.blogspot.com/-tiW6x503J_c/WLhSflDxIHI/AAAAAAAAD8A/EUwQJ8GmeCQzTT9OBG-KR8x9qumvVyhcwCLcB/s1600/Screen%2BShot%2B2017-03-02%2Bat%2B9.12.10%2BAM.png)

## Introduction

Nous allons tout au long de ce TP utiliser Kotlin pour créer une application Android.
Cette application Android est une application pour compositeurs de musique. Les compositeurs sur l'interface peuvent entrer des Notes de musique et créer des partitions qu'ils peuvent ensuite lire grâce au lecteur intégré.

Puisque ce TP met le focus sur Kotlin, nous vous fournirons les différentes parties Android.

## Quelques notions musicales

### Notes de musique:

![La croche en clé de sol](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2b/Audio_a.svg/220px-Audio_a.svg.png)

Une note de musique est composée de plusieurs paramètres:
- Une hauteur: la hauteur de la note détermine sa mélodie et son harmonie
- Une durée

Le lecteur musical récupère une fréquence de son et une durée en milliseconde pour produire le son.
Voici donc ci-dessous la fréquence de chacune des notes (On oubliera pour simplifier les choses les # et les bémols).
* Do: 32.7
* Ré: 36.71
* Mi: 41.20
* Fa: 43.65
* Sol: 49
* La: 55
* Si: 61.74

Voici ci-dessous quelques rythmes simples de notes en fonction du tempo (battement sur lequel les notes sont jouées)
* Croche: 1/2
* Noire: 1
* Blanche: 2

Exemple: Une blanche sera joué en 2 battements alors que deux croches seront jouées en 1 battement.

On ne va pas aller très loin avec ces 7 notes, donc pour la suite, je vais vous introduire le principe d'Octaves. Une octave est un regroupement de notes (De do à si) qui est à une certaine hauteur. Je vous ai présenté au dessus, les fréquences des notes en octave 1. Pour avoir des notes plus aiguës, il va falloir calculer la fréquence à une autre octave. Pour calculer la fréquence d'une note à une autre octave, il suffit de suivre cette formule:

`fn = f1 x 2^n`

ou f1 est la fréquence de la note en octave 1 et n est le numéro d'octave souhaité. 

### Partition

Une partition est l'endroit ou sont inscrites les notes. On va simplifier le concept en disant que c'est uniquement une suite de notes dans ce TP.

![Partition - Tchaïcovski - Le lac des cygnes](http://www.note4piano.com/img/art/couvertures/ebra094a.jpg)

## Travaux pratiques

Pour représenter les différents types on aura besoin de ces classes:
* Note
* NoteHauteur
* NoteRythme
* Partition

Vous créerez ces 4 classes dans un package music qui lui se trouvera dans (app/java).

1. Créer la classe NoteHauteur. NoteHauteur est un type énumératif comportant comme paramètre la fréquence associée à la note en octave 1 (Float)

2. Créer une fonction statique dans la classe NoteHauteur: stringToNoteHauteur(s : String): NoteHauteur. Ajouter le corps suivant à la fonction (adaptez le en fonction des types énumérés que vous avez produit:

`            when (s) {
                    "Do" -> return DO
                    "Re" -> return RE
                    "Mi" -> return MI
                    "Fa" -> return FA
                    "Sol" -> return SOL
                    "La" -> return LA
                    "Si" -> return SI
            }
            error(R.string.errorHauteurString)
`

3. Créer la classe NoteRythme. NoteRythme est un type énumératif comportant comme paramètre "temps" la durée en battements associée à la note (Float).

4. Créer une fonction statique dans la classe NoteRythme: stringToNoteRythme(s : String): NoteRythme. Ajouter le corps suivant à la fonction (adaptez le en fonction des types énumérés que vous avez produit:

`           when (s) {
                "Blanche" -> return Blanche
                "Noire" -> return Noire
                "Croche" -> return Croche
            }
            error(R.string.errorRythmeString)
`

5. Créer la classe Note en utilisant une data class. Note est une classe qui a comme paramètres:
* Une hauteur
* Un numéro d'octave (Int)
* Un rythme
* Une frequence (ce paramètre est uniquement utilisé pour calculer la fréquence en fonction de la hauteur de la note et de l'octave).

6. Créer une fonction: calculeFrequence() dans la classe Note. Cette fonction calcule la nouvelle fréquence de la Note en fonction de l'octave et de la hauteur et l'assigne à: frequence. Appelez cette fonction dans le constructeur.

7. Surcharger la méthode toString() de la classe Note afin de pouvoir afficher la description d'une note sous cette forme: "Hauteur Octave Rythme". Exemple: Do 2 Blanche

8. Créer la classe Partition. Celle-ci hérite de ArrayList<Note>

9. Créer une fonction toStringList(): ArrayList<String>. Elle transforme la partition en une liste de chaînes de caractères décrivant chacune des notes de la partition.

10. Créer une classe Output dans un package musicoutput. Copier coller le code java suivant à l'intérieur et transformez le en Kotlin grâce à l'outil:

`

package musicoutput;

        import android.media.AudioFormat;
        import android.media.AudioManager;
        import android.media.AudioTrack;

public class Output2 {

    private static AudioTrack generateTone(double freqHz, int durationMs)
    {
        int count = (int)(44100.0 * 2.0 * (durationMs / 1000.0)) & ~1;
        short[] samples = new short[count];
        for(int i = 0; i < count; i += 2){
            short sample = (short)(Math.sin(2 * Math.PI * i / (44100.0 / freqHz)) * 0x7FFF);
            samples[i + 0] = sample;
            samples[i + 1] = sample;
        }
        AudioTrack track = new AudioTrack(AudioManager.STREAM_MUSIC, 44100,
                AudioFormat.CHANNEL_OUT_STEREO, AudioFormat.ENCODING_PCM_16BIT,
                count * (Short.SIZE / 8), AudioTrack.MODE_STATIC);
        track.write(samples, 0, count);
        return track;
    }
}

`

Vous pouvez maintenant vous amuser à lancer l'application sur l'émulateur. Ajoutez des notes à votre partition puis jouez la partition. 

Quelques airs connus (Lancez les et devinez les):

- Do Croche, Ré Croche, Mi Croche, Do Croche, Ré Noire, Ré Croche, Mi Croche, Fa Noire, Fa Noire, Mi Noire, Mi Noire, Do Croche, Ré Croche, Mi Croche, Do Croche, Ré Noire, Ré Croche, Mi Croche, Fa Noire, Sol Noire, Do Noire
- Do Croche, Ré Croche, Mi Noire, Sol Noire, Mi Noire, Ré Noire, Do Blanche, Do Noire, Mi Croche, Sol Croche, La Noire, Do2 Noire, Si Noire, Sol Noire, Mi Blanche, Fa Croche, Mi Croche, Ré Noire

Bonus: Si vous avez encore du temps, vous pouvez vous entraîner sur les différents idioms de Kotlin: [ICI](https://try.kotlinlang.org/#/Kotlin%20Koans/Introduction/Hello,%20world!/Task.kt) .