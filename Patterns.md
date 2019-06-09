# Patterns

Patterns are a way of saving how blocks should be placed. You have a lot of different patterns, that all result in different outcomes. Right now, there are 3 types of patterns:

### BlockPattern
The BlockPattern is a pattern of one block. This means that if you use a block setting method, every block that is set will be set to the specified block.

### MorePattern
The MorePattern is a pattern of multiple blocks. When applied to a block, it chooses a random material from the blocks given.

### ChancePattern
The most complicated pattern is the ChancePattern. This pattern will determine what material the block should be set to by chance. You can give a certain material a certain chance.
If you have 4 items, and the chances are 25% for all, it does the same as MorePattern: it picks a random one, based on the chance.

If you want your users to, for example, create their own Pattern from a String, you can use the Patterns class to parse a Pattern from a String.
Patterns class: https://github.com/Efnilite/Redaktor/blob/master/src/main/java/com/efnilite/redaktor/object/pattern/Patterns.java

View the Pattern interface here: https://github.com/Efnilite/Redaktor/blob/master/src/main/java/com/efnilite/redaktor/object/pattern/Pattern.java