![](https://i.imgur.com/8HnnBvk.png)

Patterns are a way of saving how blocks should be placed. This is used in commands and in the API.
The patterns used by Redaktor are basically the same as the ones used in WorldEdit. There are, however, a few exceptions.

Here are some examples:
`stone` This will just set the area to stone.

`stone,air` This will make a 50-50 divide between stone and air. Example:

![Alt Text](https://media.giphy.com/media/XF3qvFqf1mRyTmUDe0/giphy.gif)

`stone,air,grass_block` If you have more then 1 material in a pattern, it will have a random chance of picking one of the materials you listed. Example:

![Alt Text](https://media.giphy.com/media/U6RtXvKaSIbpAPg88H/giphy.gif)

`#planks` This will set the area to all available planks. Example:

![Alt Text](https://media.giphy.com/media/RGS44IddvlhkFL0QN6/giphy.gif)

`#planks,#slabs` This will set the area to all available planks and all available slabs (the same as `stone,air`)
View all available types [here](https://github.com/Efnilite/Redaktor/blob/master/src/main/java/com/efnilite/redaktor/pattern/BlockTypes.java#L13). Example:

![Alt Text](https://media.giphy.com/media/XxRLUBBzZFjaHX22bR/giphy.gif)

`&stone` This will set the area to stone with different types of data. For example, if you use `&stone_stairs`, it will set a random direction and a random waterlogged stat.

# API

Patterns are a way of saving how blocks should be placed. You have a lot of different patterns, that all result in different outcomes. Right now, there are 3 types of patterns:

### BlockPattern
The BlockPattern is a pattern of one block. This means that if you use a block setting method, every block that is set will be set to the specified block.

### MorePattern
The MorePattern is a pattern of multiple blocks. When applied to a block, it chooses a random material from the blocks given.

If you want your users to, for example, create their own Pattern from a String, you can use the Pattern$Parser class to parse a Pattern from a String.
View the Pattern Parser [here](https://github.com/Efnilite/Redaktor/blob/master/src/main/java/com/efnilite/redaktor/pattern/Pattern.java#L33)

View the Pattern interface [here](https://github.com/Efnilite/Redaktor/blob/master/src/main/java/com/efnilite/redaktor/object/pattern/Pattern.java)