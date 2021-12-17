# Post-Game secrets

## What is hidden at the GPS coordinates?

<details>
<summary>
Answer
</summary>

- A person (known as 'nutsfornuts' in the Inscryption Discord) [went to the location and livestreamed his progress](https://twitter.com/DMullinsGames/status/1451226445313810433).
- His phone battery almost ran out, so he went back to a shop near the forest
- Daniel Mullins (the creator of the game) as well as (the actor of) Luke Carder went to a pub near the forest were they met up with him.
- All three of them went back to the spot in the forest.
- What happened next is documented here: https://clips.twitch.tv/ArbitraryHotCockroachPicoMause-w4I4hGivhsCmFXUM

...

</details>

<details>
<summary>
Answer Part 2
</summary>

- We now know that the 'the game creator kills people that dig up floppy' was a skit they decided upon while meeting up. Everyone is actually fine ;-)
- Nutsfornuts received the floppy (to be precise: an alternative floppy that had not been in the dirt for months, to make sure it can be read by a computer) from Daniel.
- The contents of the disk were read and (livestreamed)[https://www.twitch.tv/videos/1186211022], containing a single file called `file` that contained the text `thisguymoaned`

</details>

<details>
<summary>
Answer Part 3
</summary>

- The community was already aware of the 'ThisGuyMoaned' Reddit user being run by Daniel Mullins that was a major part of figuring out Clue 3.2
- It's believed that this was supposed to be a hint for Clue 3.2, and since the account is now deleted that belief is all but confirmed.
</details>

## I want to unlock the OLD_DATA. Where to start?

<details>
<summary>
Hint 1
</summary>
It seems that Luke has figured out a lot of this already. Closely re-watch some of his videos again, maybe you can find some clues there?
</details>

<details>
<summary>
Hint 2
</summary>
Especially watch the 'ERROR' videos closely.
</details>

<details>
<summary>
Hint 3
</summary>
Check the second-to-last ERROR video in the third and final series of videos.  
</details>

<details>
<summary>
Answer
</summary>
The second-to-last ERROR video contains the following post-it note:

![](https://lh3.googleusercontent.com/_5IHhV8XpNJAap_cbr6ckLWNNWsPsaFUHvu2XGCt-fF5j4Gyj95YY5ludpwDk5GU2Ok6WsXVwt_UMRLY4MXXTmhYfCtkONOHj2D01AUfLNcLD3o07GJdNUihf-BZT8zZdZqbQaNs=s1600)

It reads: `MYCOLOG1ST12|P3RH4PS??|BL00D$L3TT3R80X`

</details>

## Where do I even get started with this first clue?

<details>
<summary>
Answer
</summary>
This format of cypher is known from previous games that Daniel Mullins made (specifically 'The Hex').
It means that the parts split by `|`-s are separate clues which would lead to three separate answers (which, when combined, would result in the full answer cypher).

So there are three 'subclues':

- MYCOLOG1ST12
- P3RH4PS??
- BL00D$L3TT3R80X
</details>

## I have the first clue, but where is the 'lock'?

<details>
<summary>
Hint 1
</summary>
The clue is a cypher, so we need to find some place where cyphers can be entered. So 'decrypting a file' rather than 'putting a lock in a key'.
</details>

<details>
<summary>
Hint 2
</summary>
You need to somehow break out of 'Inscryption the game' into the rest of the floppy drive.
</details>

<details>
<summary>
Hint 3
</summary>
The place to do this, is just after starting a 'new game' (but before it shows graphics).
</details>

<details>
<summary>
Answer
</summary>
This is tricky to figure out if you do not have a background in programming.

Press `Ctrl + C` while the white "Loading ... " lines of text are shown.
This will 'interrupt' the game program, instead opening up a command-line interface.
Here you have a couple of commands to look around and interact with the folders and files stored on the floppy drive.

</details>

## How to interact with the CLI?

<details>
<summary>
Hint 1
</summary>
Type `help` for help.
</details>

<details>
<summary>
Hint 2
</summary>
Note that all commands are case-sensitive.
</details>

<details>
<summary>
Hint 3
</summary>
Look at the current files using `ls`.

Change directories using `cd NameOfDirectory`.

Check particular files using `open NameOfFile` (note that this only works on text files).

</details>

<details>
<summary>
Answer
</summary>
The encrypted cyphertext is the `OLD_DATA/log.txt`.

You can attempt decryption by typing `decode log.txt` followed by your current guess as to what the decryption key should be.
After this, type `save log.txt` to 'save' the decoded text to the file again.

</details>

## Clue 1.1

<details>
<summary>
The Clue
</summary>
MYCOLOG1ST12
</details>

<details>
<summary>
Hint 1
</summary>
Be sure to interact with the Mycologists a whole lot during Act 2 of the game.
</details>

<details>
<summary>
Hint 2
</summary>
After interacting enough, they will give you a 3D key to use in Act 3.
</details>

<details>
<summary>
Hint 3
</summary>
The location to use their key in Act 3 is in the 'bottom right' (the only diagonal movement in Botopia) of the corresponding location on the world map of their hut in Act 2.
</details>

<details>
<summary>
Hint 4
</summary>
During their boss battle in Act 3, they will spawn a monster whose name is very odd.
</details>

<details>
<summary>
Hint 5
</summary>
![](https://lh3.googleusercontent.com/QGgqyd5AmRQsqXB7McYPBNqaHqdTPrw1wkWiNH0wB3s8JbGrGrlTevF0mhZwhgvPQLzHAp9PsQMQ5o9UmlGPRf437o5IlmXu11t6gWJ35L_3Rb7ACBnqsEp4FyRwR8wTkte1YcRF=s1600)

</details>

<details>
<summary>
Answer
</summary>
The rest of the clue states that we need the 'first 12' characters from the creature name. So:
`918234489010`.

This is the first part of Clue 1.

</details>

## Clue 1.2

<details>
<summary>
The Clue
</summary>
P3RHAPS??
</details>

<details>
<summary>
Hint 1
</summary>
Look closely at the credits of the game.
</details>

<details>
<summary>
Hint 2
</summary>
What does 'Natas' spell backwards?
</details>

<details>
<summary>
Hint 3
</summary>
In Daniel Mullins' previous game 'Pony Island', there was an easter egg known as "A Beeper, Perhaps??".
</details>

<details>
<summary>
Hint 4
</summary>
Closely investigate the asset links in the credits
</details>

<details>
<summary>
Answer
</summary>

![](https://lh3.googleusercontent.com/ElNzIA1TCXnu-ZUM8uth3FFwVz7FIzi0VfaU_UvpKvhgS3YbL4TlmRB6ojM1cmvSBeCPV5aCpdltKMYLlAg2R3pxE-McevDJaxOI6ialqHrzumU5U8JK-WCRjY7YOSGaaDw3eC-2=s1600)

The provided link for the Beeper model does not, in fact, exist. The two question marks in the link indicates that we need to replace `P3RHAPS??` with the equivalent characters from the URL. So the second part of the cipher is `8339344??`.

</details>

## Clue 1.3

<details>
<summary>
The Clue
</summary>
BL00D$L3TT3R80X
</details>

<details>
<summary>
Hint 1
</summary>
What might 'Letterbox' mean?
</details>

<details>
<summary>
Hint 2
</summary>
'BL00D$' might be read as 'bloods' but what is it referring to?
</details>

<details>
<summary>
Hint 3
</summary>
Try visiting the bone lord in Act 2.
</details>

<details>
<summary>
Hint 4
</summary>
Visiting the Bone Lord in Act 2 requires an 'obol'. This can be obtained by playing two 'broken obol' cards during a game.
</details>

<details>
<summary>
Answer
</summary>

Visiting him in Act 2 will give you a key for Act 3. When going to him in Act 3, a special message will be shown if you have your screen in letterbox (4:3) format: `8043!$702D!!$666`

(or: “Bone !$ Lord!!$ 666” in l33t)

![](https://lh3.googleusercontent.com/yljkM8GiKCiPn29kOz3ibgVJZHxKgMGSd7ZFQ7BxBDaFAkSfIIfun0lnVHq8hdyy5ZvamJxU2dO5ADzt6A7q_kD4Gce9yFMMI3mi4CnK7zLmvRzgoRKgm-9o8uJEDe3nP9OHQI9N=s1600)

</details>

### Putting in Clue 1

<details>
<summary>
Answer
</summary>

First cypher: `918234489010|8339344??|8043!$702D!!$666`

Entering `918234489010|8339344??|8043!$702D!!$666` when decoding the `log.txt`, the normal text will change into the following:

![](https://lh5.googleusercontent.com/QKnz7xBMgggmUcJGJt-S27Is2DhpDwz6wEMn08AnJWBYu_mcckZ_mkT88X_F3WTivFUnN3Web9FPdyh9O10GpNHwQ_3bb31QJYvpBsB298K9y0-mq1CSCxxP9wnHIQ3Gz2Pmj9xh=s1600)

Note that the part above this is still unreadable cyphertext.

But there are new clues between the `<` and `>`s!

Putting these together gives `SE:167BP:TRU|23K2F!00R|ARCHIV$NEW#GAME?`

</details>

## Clue 2.1

<details>
<summary>
The Clue
</summary>
SE:167BP:TRU
</details>

<details>
<summary>
Hint 1
</summary>
These letters form a bunch of abbreviations.
</details>

<details>
<summary>
Hint 2
</summary>
'SE' stands for 'Save Editing' and/or 'Story Event'
</details>

<details>
<summary>
Hint 3
</summary>
Something changes in your game if you alter your `SaveFile.gwsave` file (in the Inscryption steam folder)
</details>

<details>
<summary>
Answer
</summary>
Open up your `SaveFile.gwsave` and make the following changes.

Type "167" in your completed events object:
![](https://lh3.googleusercontent.com/g_lEu5w6Ylhx-n6ncFjgjVYm9gpEfosetgkIqXVLh3mIafjVswsYAeSVNNZBZZMp8f9tTO-2Sqnd0HQppZa-2lv1gjv4PrInW7G7BdWwGN5uS-5cxtR94rP2xi91aOWtYzJBQDlK=s1600)

Set "bonelordPuzzleActive" to "true":
![](https://lh6.googleusercontent.com/hmwkWUk27Rcj1-r-fGTXcEoH43uvBTa2KTi9QSK16Ah0bTnyVQODqP6PrXnTMKtgr46VLscT9a7M_HAuuwIyssc9iToneq6yH11-1Y80f9UBSL76KYFueYXLQ4Uu9oHmVZJuEsVR=s1600)

and then go (through e.g. chapter select) to chapter 2 (Leshy's cabin post-tutorial), you can click on the Bone Lord's skull many times.

When his eyes glow red, he will show the following message: `IAMLRNED2MCH`.
(Note that it is normal that the game will crash after this).

This is the first part of the second code.

</details>

## Clue 2.2

<details>
<summary>
The Clue
</summary>
23K2F!00R
</details>

<details>
<summary>
Hint 1
</summary>
Read these as two separate parts: 23k2 and F!OOR
</details>

<details>
<summary>
Hint 2
</summary>
Re-watch Luke's videos
</details>

### Clue 2.2.1

<details>
<summary>
Hint 3
</summary>
The pig == 2. Read up on the Karnöffel game :-).
</details>

<details>
<summary>
Hint 4
</summary>
The '3' refers to the triple attack. There is only one card which has this.
</details>

<details>
<summary>
Hint 5
</summary>
The 'k' refers to a card with 'king' in its name.
</details>

<details>
<summary>
Answer
</summary>

You need to play the following cards in the order listed in the hint:
![](https://lh3.googleusercontent.com/FmTYN8zXzZLuXRVNE7GEiDiZbF_Wt-bE190W1RNtHNoZi0ByKSECHVD685LeOcrg4MLmmZrN1Te-Gg9puqBKnWMQ6IPd6H5k8F2gekoyvYe9OyEImU4ei1gtr9vlp5CkQg)

This gives us `STOP`, the first part of the code.
</details>

### Clue 2.2.2

<details>
<summary>
Hint 6
</summary>
The same video also has another post-it
</details>

<details>
<summary>
Hint 7
</summary>
F!OOR reads like M!RROR RORR!M which is in the Act 1 rulebook (one of the kraken abilities).
</details>

<details>
<summary>
Hint 8
</summary>
Read something both on a 'floor' and a 'roof'.
</details>

<details>
<summary>
Hint 9
</summary>
Look for it in Act 2
</details>

<details>
<summary>
Answer
</summary>
Leshy's cabin in Act 2 contains the safe code. But next to it his cabin has 4 planks missing on the left and 1 on the right.

![](https://lh4.googleusercontent.com/r6qu0kbd0Mwqz_BEyz_S4efsUZVKKcF8WXPuazwH6zofSl_cb7Fq1gn0RRdBnU1WeF0MiiOY-bv3Su4sgL8Owbt3v3Z48UJSNFPcIGFlLHvVRDWJUhk9G0pDDbv7T-JCZukC-32b=s1600)

This makes the second part of the code part of the code `27341`.

Making the full second part `STOP27341`.

</details>

## Clue 2.3

<details>
<summary>
The Clue
</summary>
ARCHIV$NEW#GAME?

This one again is split in two parts separated by the `$`.

</details>

### Clue 2.3.1

<details>
<summary>
Hint 1
</summary>
Remember the Archivist?
</details>

<details>
<summary>
Hint 2
</summary>
Listen carefully to his music
</details>

<details>
<summary>
Hint 3
</summary>
I hope you are able to decode Morse.
</details>

<details>
<summary>
Hint 4
</summary>
The morse you can hear during the Archivist's song spells out `-... .. --. . .- .-.`
</details>

<details>
<summary>
Answer
</summary>

The morse spells `BIGEAR`.
This refers to Reginald/Barry. But also on its own it is part of the decoded cypher.
</details>

### Clue 2.3.2

<details>
<summary>
Hint 5
</summary>
There is another place to use your Morse skills.
</details>

<details>
<summary>
Hint 6
</summary>
This one is related to light flickering.
</details>

<details>
<summary>
Hint 7
</summary>
The 'new game' button in Act 3. (note that in Act 1 it flickers in an irregular pattern).
</details>

<details>
<summary>
Answer
</summary>

It spells out `NOCHANCE`.

The final clue turned out to be:

`BIGEAR$NO#CHANCE`

</details>

### Putting in Clue 2

<details>
<summary>
Answer
</summary>

Second cypher: `IAMLRNED2MCH|STOP27341|BIGEAR$NO#CHANCE`

Note that to use this clue,

- go back to the CLI.
- decode `log.txt` with the first cypher
- `save log.txt`
- decode `log.txt` with the second cypher.

Resulting text:
[](https://lh4.googleusercontent.com/nj16Uj11iipUXVliB7JngdkP457uFu_jUOl9hJZMPcF5YlhCYbYig1GffAlX-84Bz4PJiqkEVKmWPR4aHTGHZIUHbHROUpn4xtALkIM5wO3FkLA4_MPZXg0ck9XPzgiDBjWKTifq=s1600)

This is Polish.

<details>
<summary>
Polish Translation
</summary>

> [1b] I have failed to break that encryption.<BCK2B3> I shouldn't even be, but what can I do to kill the fucking time?
>
> [2b] You fucking idiot. the fate of the WORLD, if you take further effects into account ... and throw it into a chest with lots of identical disks? Now we gotta kiss these fucking Russians' shoes or risk a <GNN!NGIMA> worst fucking fate. I certainly have better things to do than read and reread this very secret disc. But <NATEE##|B1> no, you fucking idiots at GameFuna have to finish your game. ITS FUCKING <RCHK1N$> COVER, PEOPLE! [4c] Nobody will play it. Just give me a Super Weasel Kid clone so that I can print it out lest he knock on mine at eleven o'clock in the evening<$56-57M> A Russian with a rise of 8 feet. [5c]

New stuff between `<` and `>` spell: `BCK2B3GNN!NG|MANATEE##|B1RCHK1N$$56-57M`.
This is the third clue.

</details>
</details>

## Clue 3

### Clue 3.1

<details>
<summary>
The Clue
</summary>
BCK2B3GNN!NG
</details>

<details>
<summary>
Hint 1
</summary>
You might like to know that Inscryption is based on a Ludum Dare game called 'Sacrifices must be made'.
</details>

<details>
<summary>
Hint 1
</summary>
There is a difference between the original version of SMBM and the post-LD version. Be sure to play the original version (without the bugfixes).
</details>

<details>
<summary>
Hint 3
</summary>
The original version of the LD game checks for a `cipher.cipher` file if you finish it. (The 'bugfix' version does _not_ do this).
What cipher to enter?
</details>

<details>
<summary>
Hint 4
</summary>
Use the cipher obtained from Clue 2: `IAMLRNED2MCH|STOP27341|BIGEAR$NO#CHANCE`.
</details>

<details>
<summary>
Answer
</summary>

By doing this and then completing the game, it will print the message 
![](https://lh4.googleusercontent.com/rt9ro9tL_SjDbi7JnpWceNsZ-JRkIcjOXp4WGXdySO9tjnllY8K7KT2CFvStJK2lvL6OnvVLAS2ML5ILXGSyJFaVLsRsPXy4zWj15-rO7S9BfOHQr-cPcR5tUPpGII72d-tfhaMF=s1600)

`WHTL!ESAHEAD`

'What lies ahead' in l33tspeak.

</details>

### Clue 3.2

<details>
<summary>
The Clue
</summary>
MANATEE##
</details>

<details>
<summary>
Hint 1
</summary>
A manatee is a water animal.
</details>

<details>
<summary>
Hint 2
</summary>
There is a reference to a card game that has to do with water somewhere.
</details>

<details>
<summary>
Hint 3
</summary>

![](https://lh4.googleusercontent.com/k1mo-ZsrxI0FQwAAtMd4P6jiz9Wa-T4WA_AGyRwa6l4dFPB76FI_d017efvjBMz4_NL9D1tFLW7GmEfQV_8VdeqNmA57GjNQpybeW6WJgzzyeQrDuObnPxsBuGjgydUMNBqAA9Rw=s1600)

Maybe something about these 'Aqua Romans' can be found elsewhere?

</details>

<details>
<summary>
Answer
</summary>
It turns out that the Aqua Romans are a 'Smashup' card game idea which Daniel Mullins made many years ago.

See

- https://imgur.com/a/2FCuD
- https://www.reddit.com/r/smashup/comments/7gb5c7/id_like_to_share_my_first_custom_faction_the_aqua/
- https://boardgamegeek.com/thread/1892657/article/27571251#27571251

The solution is `ANTONY###`, referring to the 'Manatee Antony' card.

![](https://lh4.googleusercontent.com/GlBkmKaVcWLMBeLsLKgcnfQlsN0n7CwvtJOaDFhQvQT65rMvfchOXOUYk-_b7eIaRtb_ReXELhFWiK4tq0DKJn1aKoCHSCSzLE_8ytj6J9vT3J7sUTVhmwmP20MsCMOwHQ5oZmA4=s1600)

</details>

### Clue 3.3

<details>
<summary>
The Clue
</summary>
B1RCHK1N$$56-57M
</details>

<details>
<summary>
Hint 1
</summary>
This is again a clue in two parts, separated by the `$$`
</details>

#### Clue 3.3.1

<details>
<summary>
Hint 2
</summary>
We have seen the Birchkin elsewhere in the game.
</details>

<details>
<summary>
Hint 3
</summary>

The Birchkin is shown in the first of Luke's videos

![](https://lh3.googleusercontent.com/jjWpgI2DIcqHC9BGPM0RUKzX6Y4lcBO1NpSeRoP8D7qwD9Rn604IJJ0kaSxJ6BdBEjgwqgf2HgX1W872kmbBmfqkEvQ62p1v7Xo6osj3n9LSFa_VRo5oWMiwAwpwRxsV321xJYgT=s1600)

Try looking also for the Birchkin in the extended Daniel Mullins universe.

</details>

<details>
<summary>
Hint 4
</summary>
The Birchkin was featured in an earlier never-released game called 'Catch Monsters'.
</details>

<details>
<summary>
Answer
</summary>
The Birchkin is the only monster with the 'Pacifism' ability.

![](https://lh4.googleusercontent.com/wB6LQUi5MjTJqrdXtV_upEBejUSDYjVMLJUn2e-Zj7SbteAfA8AJGvx1TZkkLracFSQnvFbqeD3hBcinTEVx8ve0fhUIL8KT4FU7qMxEBTQGtw_IYbC4CwGpZX61SzgfJelHTHNn=s1600)

`PACIFISM` is thus the first clue.

</details>

#### Clue 3.3.1

<details>
<summary>
Hint 4
</summary>

`56-57M` refers to another game which Daniel Mullins made (free to play).
</details>

<details>
<summary>
Hint 5
</summary>

The game is `Beneath the Surface`
</details>

<details>
<summary>
Hint 6
</summary>
Try fishing between 56 and 57 meters deep.
</details>

<details>
<summary>
Hint 7
</summary>
There is a chance of finding an old disk there. It prints as

`OjiiJz2XaVLh3KW/Kt9KDUzqamfn6nfo7pGnxOv7VRL/VN7V7`

How to decrypt it?

</details>

<details>
<summary>
Hint 8
</summary>

This game looks for a `cipher.cipher` file to be placed in the same directory as the game itself.
_(We know this from other Daniel Mullins games which do the same)_

Which cypher to use?

</details>

<details>
<summary>
Hint 9
</summary>

Using the first cypher, `918234489010|8339344??|8043!$702D!!$666`, the message seen when fishing up the old disk is decrypted.
it is shown as:

```
Wh0 kn0ws wh4t secrets 4re inscr!b3d upon it?
```

How can we put this in the final cipher?

</details>

<details>
<summary>
Answer
</summary>

We need the non-letters from the answer to ensure the cipher has the proper length.  
Thus  
`Wh0 kn0ws wh4t secrets 4re inscr!b3d upon it?`  
turns into  
`0044!3`

</details>

### Putting in Clue 3

<details>
<summary>
Answer
</summary>

Third cypher: `WHTL!ESAHEAD|ANTONY###|PACIFISM$$0044!3`

Adding this into `log.txt` decrypts the final part:

![](https://lh5.googleusercontent.com/zW4eKlVpNo2pXgagkystXVhLOlwSoMS46aOYjhOy0HPi8L6yDZn8Fuy_yA1GoEKI-OcAQYCvAWNSsELJYZTIJQtDk-8lH1QsTA8kSXbQwQvNQtwzDwNWuCQ9Vk6XY6iclbp3E-q9=s1600)

> [1a] This is it. This transcribed journal page reveals the very location of Herr Hitler's rotting corpse and, more importantly, the precisely ordered deck of cards in his jacket pocket (The Karnoffel Code). I cracked the encryption last night. My situation here in the USSR is delicate, but I believe this intelligence warrants an action that may blow my cover. [1c] I am now prepared to smuggle the disk out of Moscow to West Berlin, then on <DATA CORRUPTED. FOR ANY QUALITY CONCERNS PLEASE CONTACT KAMINSKI DATA STORAGE MFG. https://www.|kaminskim|fg.com/orderform> Boston. The disk is carefully concealed among many blank ones. [2b] [2c] I believe his plan will work. And if it does not? Better to lose this old data than allow the Soviets an opportunity to use it.
>
> [2a] How fitting. [3c]

To read everything in chronological order, use the text snippets with the right numbering between the `[..]` at the appropriate places.

---

But there is a new clue between the `<` and `>`! It seems to be an URL!

</details>

## Clue 4

<details>
<summary>
The Clue
</summary>
`https://www.|kaminskim|fg.com/orderform`
</details>

<details>
<summary>
Hint 1
</summary>

You can go to https://www.kaminskimfg.com/orderform

_NOTE: This used to show a form. But after many people entered it, it was replaced by a 'wait for your orders' page._

<details>
<summary>
Before and after
</summary>

Original:

![](https://lh3.googleusercontent.com/rdrcLOOAntnyt5lKViZl8IsFEfjN2x_48cHKeZuoPYanLyusYF-eo8vXuZIze636ccGoTZ1DOHl5dsLa8wVd0NAzASaS087QdOY_aMQTURE3jS3A5VgDAca-RS7dQQv5_6yS4bg7=s1600)

Current:

![](https://lh6.googleusercontent.com/81_iK_zZSRrxQtPguh0ADHCF3Mvwqk3CzDZv_SOZd9tZ-gUsyWFVlngFJvFSeZOUWdDsjs-_BDkb_hgmmmRSMa8hvt3vqt_GiYzjubhfh_nfZHGDHpuC3A3h9FaBNQ9oX7p2svuA=s1600)

</details>
</details>

<details>
<summary>
Answer
</summary>

Presumably entering your mailing address was the answer to this clue, though I'm not sure if that's confirmed. Either way, multiple people received something in the mail and those items will be discussed below, using [DaBigKahuna's Big Ol' Catch-Me-Up Inscryption Guide(Secret Ending Hunt)](https://docs.google.com/document/u/2/d/e/2PACX-1vTXY6k5k-6p_kjjI_scaBtAjn495e9HqOz8vl95YSBdycjcfU1TUjjT6uWv5b-1R0xvC1SZxGV99Qt7/pub) as reference.

</details>

## Final Clue

<details>
<summary>
The Clue
</summary>

Kaminski Backup Disks were received by multiple individuals, presumably people that entered their information in the form of the Kaminski site. They are listed below in the order they were received in the mail.

</details>

<details>
<summary>
Disk 1
</summary>

The first Kaminski disk arrived and progress opening it was [livestreamed](https://www.google.com/url?q=https://www.twitch.tv/videos/1189224338&sa=D&source=editors&ust=1639707838422000&usg=AOvVaw0TDOYrjuHa9VsA3ZcZ1riy).

<details>
<summary>
Images
</summary>

![](https://lh3.googleusercontent.com/oYDW2jYSOuck2vnOaZdqrLa9SQ5b7Oo2h0FjIxvY-beDcc7SFyGL8WCguR0s17hnZ83BA2s7f_cjVmU6LIqBdH49WQ0FSb1CrPJrAgwSNOgTsIgY83WufTpUPI3Y3icozw)

![](https://lh4.googleusercontent.com/SUkkKU8KlYrwg2oENSTwH3v4pvFLh3Ncz1n7yvqIiWkbMnRX8rKxbYIXXkrqr89Mf65193prQaddMz79pO4A7Y00aXf9jJ5F7fft3mHz0fDe1Ha0rXpLQmzu7QVv520S4A)

</details>

The floppy disk contained a single file, with the filename `backup_#2#.txt`

Contents:

    ####QZ6h###


    |PLAYING##|


    ##e E##

Due to the filename and contents replaced with `#` signs, it was assumed that there were two other floppy disks with the remaining contents.

It was also assumed that the first line might refer to a YouTube video ID, the second line is the middle part of another three part cypher due to the pipes, and the last line stands for `the End

Even though this was only a third of the answer, people were able to put together the fourth and final cypher by coming up with possible solutions that would fit with both `|PLAYING##|` and the assumed `the End`. The answer is shown below.

</details>

<details>
<summary>
Disk 2
</summary>

The floppy disk contained a single file, with the filename `backup_##3.txt`

Contents:

    ########TS0


    |NSCRYPTIONFRIEND


    ### #nd

The package was addressed to Luke Carder.

<details>
<summary>
Images
</summary>

![](https://lh5.googleusercontent.com/yg42LNh3VEe0Dnbe4bW8SLqP82pgrgwYItk9TdiQ4PYENTN2V4DRXreH8D1HQSrBTU0EDyOYpuq4POFqhlgLiVGH_bkRrg4zxlFrO7xcBtxo9L62f4kpZ_bwpAPiwlJTsg)

</details>
</details>

<details>
<summary>
Disk 3
</summary>

The floppy disk contained a single file, with the filename `backup_1##.txt`

Contents:

    e-Fu#######


    THANKYOUFOR#||


    Th# ###

<details>
<summary>
Images
</summary>

![](https://lh3.googleusercontent.com/cKZFiemAdbq2c_HlX6vpsaEr9Ls9SNPNn5Dgfp3uWfT1JEOb0JMHDVpwoMf8d8ZGsM_Yl2yBi8hk5RUjLAUgZFP4Ktdc2UFh9soqPFB3Tt2anx9sOMewZfFfibWKdrj1OQ)

</details>
</details>

<details>
<summary>
Answer
</summary>

The complete contents of all three disks:

    e-FuQZ6hTS0

    THANKYOUFOR#|PLAYING##|NSCRYPTIONFRIEND

    The End

<details>
<summary>
The Final Cypher
</summary>

Final cypher: `THANKYOUFOR#|PLAYING##|NSCRYPTIONFRIEND`

As before, decode and save `log.txt` using the first three cyphers if you haven't already, and then decode with the final cypher.

The final part of `log.txt` is shown here, in Russian:
![](https://lh6.googleusercontent.com/E5irbGya3vX0wFDnobGU3hqEVaDUmN5L3uqKxSH2EhtoD-2oDHoNpEd14-PzEDUei2iy1dTVmGLV9ZldXFUzaCFH5PJ-SwwDFrz3gav7A7dAwODoxSIVSk42PURPh9-l-w)

<details>
<summary>
The translated Russian
</summary>

April 30th, 1945

TOP SECRET INFORMATION

Me and my comrade Maxim took photographs of the corpse and buried it at the drop-off spot at \<DATA CORRUPTED. FOR ANY QUALITY CONCERNS PLEASE CONTACT KAMINSKI DATA STORAGE MFG.\> [1a].

We are currently awaiting further instructions in a local tavern, playing a lot of Durak accompanied with a few glasses of vodka[2a].

We are full and satisfied, yet we didn't say a word about the work we've done today. We feel like we're coming close to the End of such a long journey.[1b]

</details>

<details>
<summary>
Combining all logs using the [..] references
</summary>

April 30th, 1945

TOP SECRET INFORMATION

Me and my comrade Maxim took photographs of the corpse and buried it at the drop-off spot at \<DATA CORRUPTED. FOR ANY QUALITY CONCERNS PLEASE CONTACT KAMINSKI DATA STORAGE MFG.\> [1a].

- [1a] This is it. This transcribed journal page reveals the very location of Herr Hitler’s rotting corpse and, more importantly, the precious deck of cards in his jacket pocket (The Karnoffel Code). I cracked the encryption last night. My situation here in the USSR is delicate, but I believe this intelligence warrants an action that may blow my cover. [1c]
  - [1c] Yeah, it did. Poor old Barry Wilkinson (a.k.a. Big Ear) was imprisoned literally hours after these words were written to the disk. He did eventually get back to the states but I have not had any luck contacting him... There are actually a shit ton of Barry Wilkinsons! And it might not even be his real name. 
- [1a...] I am now prepared to smuggle the disk out of Moscow to West Berlin, then on <DATA CORRUPTED> Boston. The disk is carefully concealed among many blank ones. [2b][2c]
  - [2b] Fucking idiot. The fate of the WORLD if you consider the far-reaching effects... and throw it into a chest with lots of identical disks? Now we have to kiss these fucking Russians' shoes or risk the worst fucking fate. I certainly have better things to do than read and reread this top-secret disc. But no, the fucking idiots at GameFun have to finish their game. IT'S A FUCKING COVER, PEOPLE! [4c]
    - [4c] Fuck you too Mr. Kaminski! They never told us that.
  - [2b...] Nobody is playing this. Just give me a Super Weasel Kid clone so I can print it out so it doesn't knock on my door at eleven o'clock in the evening by an 8-foot Russian. [5c]
    - [5c] Yes, he is equally angry in person.
  - [2c] Eureka! That explains so much actually. I could not figure out why this disk would be tossed into a crate with a bunch of blank ones. Barry's plan to smuggle it out this way seems contrived at best, but I can't imagine the pressure he was under over there.
- [1a...] I believe this plan will work. And if it does not? Better to lose this old data than allow the Soviets an opportunity to use it.

We are currently awaiting further instructions in a local tavern, playing a lot of Durak accompanied with a few glasses of vodka[2a].

- [2a] How fitting. [3c]
  - [3c] Indeed, Barry, indeed.

We are full and satisfied, yet we didn't say a word about the work we've done today. We feel like we're coming close to the End of such a long journey.[1b]

- [1b] I couldn't crack that encryption. I shouldn't even be, but what can I do to kill the fucking time?

</details>
</details>

<details>
<summary>
The YouTube Video
</summary>

The first line on the disks was in fact a YouTube video, and it can be seen here:  
https://youtu.be/e-FuQZ6hTS0

PSA: The ‘Lucky Carder’ YouTube-channel (this one) is created and maintained by a group of moderators from the Daniel Mullins Discord server (together with Kevin Saxby, the actor playing Luke Carder).  It is not canon nor a part of this ARG, and Daniel Mullins is not involved in it.

</details>


And the final line, The End, signifies the ARG is now over.

</details>
