# Introduction

The battle system for Midior Shower consists of half of the game. During a battle, a player's Cleffian will utilize their magical connection with the musical underpinning of the universe to cast motifs and fell their enemies in epic battles. The system itself aims to facilitate this process as feasibly possible, and it is explained here.

## 1. A Battle Starts

The first things that occurs when a battle starts is determining who acts first. To do so, the innate sign of both player and enemy are compared to the sign of the piece of the battle. Whichever entity is closest in order to the sign of the song goes first. Here are a few examples demonstrating who would open in various situations:

```
1 Aries
2 Taurus
3 Gemini
4 Cancer
5 Leo
6 Virgo
7 Libra
8 Scorpio
9 Saggitarius
10 Capricorn
11 Aquarius
12 Pisces
```

```
CASE A
Player Sign: Pisces
Enemy Sign: Sagittarius
Piece: 
  id: 'b4b455bf-cb64-4aea-9537-73792cb8bdcf'
  sign: Signs.Aries
  tempo: 120
  assets:
    song:
      title: "Example Title"
      artist: "Example Artist"
      file: /path/to/file

Outcome:
The player's sign is Pisces, which has a value of 12. The enemy has a sign of Sagittarius, which has a value of 9. The song's sign is Aries, which has a value of 1. In this case, the player is only a distance of 1 from the song, while the enemy is 4. This means that the player will go first.

```

_Note: in the event that both the layer and the enemy are the same distance from the song's sign, the first entity to hit the key corresponding to the song's sign will go first.