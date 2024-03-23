# Window length restrictions

When translating, there are several types of character length restrictions that we must abide by to make sure the text fits into the targeted window. This is a non-comprehensive list of what we've run into so far:

| Lines per window | Max characters per line |
| :----------------: | :----------------------------: |
| Quest/Request Descriptions | `6` | `46` |

# Tag restrictions

The game uses internal variables in several of their strings that expand to actual words as the event is encountered in game. These must be considered when adhering to the length restrictions above to make sure your text doesn't overflow into the margins. Here is an incomplete list of current tags we run into and the number of characters you will need to calculate against the max characters per line:

| Tag | Character count | Purpose |
| :---: | :---------------: | :-------: |
| `<pc>` | `16` | Replaced with the player's name. |
| Any `<kyodai>*` | `16` | Replaced with the player's brother or sister's name. |

# Window specifics

Here's a general breakdown of what the windows look like and any specific rules you'll need to know about said window.

## Dialog

<img src="https://github.com/dqx-translation-project/dqx_translations/assets/17505625/3ea7036f-0077-46ed-9b4b-5eb778753945" width=300 align="right">

| Lines per window | Max characters per line |
| :----------------: | :----------------------------: |
| `3` | `46` |

Dialog windows that need more than three lines of text must be broken up by a `<br>` tag, which makes the text continue on to the next page. The `<br>` tag must be placed on its own line like so:

```
This is a test sentence. It must
run over three lines in order for
you to see how this behavior works.
<br>
See how I used a tag here? <pc> would
be proud.
```

## Monster descriptions

<img src="https://github.com/dqx-translation-project/dqx_translations/assets/17505625/5888f79e-a3f9-4fb8-b5a5-cd5d46ae8fcb" width=300 align="right">

| Lines per window | Max characters per line |
| :----------------: | :----------------------------: |
| `4` | `23` |

<br><br><br>

## Item names

<img src="https://github.com/dqx-translation-project/dqx_translations/assets/17505625/0aabe45d-558b-4999-9366-c4126fa0215c" width=300 align="right">

| Lines per window | Max characters per line |
| :----------------: | :----------------------------: |
| `1` | `23` |

<br><br><br><br><br><br><br><br>

## Item descriptions

<img src="https://github.com/dqx-translation-project/dqx_translations/assets/17505625/c9153213-41e4-4f11-a0f2-a9bd61798b54" width=300 align="right">

| Lines per window | Max characters per line |
| :----------------: | :----------------------------: |
| `3` | `15` |

<br><br><br><br><br><br><br><br>

## Quest descriptions

<img src="https://github.com/dqx-translation-project/dqx_translations/assets/17505625/573bc223-903d-4274-92d8-889189316d18" width=300 align="right">

| Lines per window | Max characters per line |
| :----------------: | :----------------------------: |
| `6` | `46` |