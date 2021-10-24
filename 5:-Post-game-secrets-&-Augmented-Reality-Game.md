# Post-Game secrets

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
In Daniel Mullins' previous game 'The Hex', there was an easter egg known as "A Beeper, Perhaps??".
</details>


<details>
<summary>
Hint 3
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

Besides his normal secrets (giving you a special card and a key for Act 3), a special message will be shown if you have your screen in letterbox (4:3) format: `8043!$702D!!$666`

(or: “Bone !$ Lord!!$ 666” in l33t)
</details>
