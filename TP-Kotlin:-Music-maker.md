# TP Kotlin: Music Maker

## Introduction

Nous allons tout au long de ce TP utiliser Kotlin pour créer une application Android.
Cette application Android est une application pour compositeurs de musique. Les compositeurs sur l'interface peuvent entrer des Notes de musique et créer des partitions qu'ils peuvent ensuite lire grâce au lecteur intégré.

Puisque ce TP met le focus sur Kotlin, nous vous fournirons les différentes parties Android.

## Quelques notions musicales

### Notes de musique:

Une note de musique est composée de plusieurs choses:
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
`f1 x 2^n`
ou f1 est la fréquence de la note en octave 1 et n est le numéro d'octave souhaité. 

### Partition

Une partition est l'endroit ou sont inscrites les notes. On va simplifier le concept en disant que c'est uniquement une suite de notes dans ce TP.

## Travaux pratiques

Pour représenter les différents types on aura besoin de ces classes:
* Note
* NoteHauteur
* NoteRythme
* Partition

1. Créer la classe NoteHauteur. NoteHauteur est un type énumératif comportant comme paramètre la fréquence associée à la note en octave 1

2. Créer la classe NoteRythme. NoteRythme est un type énumératif comportant comme paramètre la durée en battementr associée à la note.