#Touching
Two word are touching if any tile in `word1` is touching any tile in `word2`

#Rubbing
Two words are rubbing if are
* parallel
* **not** co-linear (they do not exist on the same line)
* touching

# Grating
Two words are grating if they are
* rubbing
* for all pairs of touching tiles there exists one pair that is not part of a word

grating ex:
is grating because `RD` is not a word
  TRY
   DOG
   
 not grating
  CAT
   TOP