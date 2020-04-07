![](https://66.media.tumblr.com/2372cd788eefd1ed840eb21079432b8d/46736d4df357d881-59/s2048x3072/e430f098bb8456da5843976ab8e0cf6319dc93f8.png)
### *On this list you can find parameters accepted by the `!embedc` and `!<embed_call> embed_edit` commands to manipulate embeds.*

## `embed_call <word>`
Define the word that summons an embed. There can't exits two embeds with the same `embed_call`. The `embed_call` can't have a space or the `"|"` symbol, besides that, all of the characters supported by UTF-8 are accepted.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696831852933152788/unknown.png) 

## `embed_title <text>`
Defines the bold white text title that appears on the upper part of the embed. It can be a phrase formed by any UTF-8 supported-characters, with the exception of the `"|"` symbol.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696973932712034355/unknown.png)

## `embed_descri <text>`
Defines the normal text block that appears below the title. `<text>` can be a sequence of phrases formed by any UTF-8 supported-characters, with the exception of the `"|"` symbol.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696974893195198464/unknown.png)

## `embed_name <text>`
Defines the top title, commonly used to define authors or origin of the information. `<text>` can be a sequence of phrases formed by any UTF-8 supported-characters, with the exception of the `"|"` symbol.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696975667102875668/unknown.png)

## `embed_url <url>`
It inserts an indicated url on the `embed_name`, so everytime a discord member clicks on the `embed_name` of the embed, he will be redirected by the link you indicated with `embed_url <url>`. `<url>` **has** to be an HTML-interpretable internet address.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696976957803462727/unknown.png)

## `embed_icon <url>`
It inserts an indicated image as a icon, at the left side of the `embed_name`. `<url>` **has** to be an image internet address, urls to Tumblr pages won't work, for example. Type and size of the image do not matter.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696977938813419520/unknown.png)

## `embed_thumbnail <url>`
It inserts an indicated image, at the top right side of the embed. `<url>` **has** to be an image internet address, urls to Tumblr pages won't work, for example. Type and size of the image do not matter.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696978638985232414/unknown.png)

## `embed_date <%Y-%M-%D %H:%M:%S>`
It sets up a countdown to the embed, every time a member calls the embed, Daenil will insert a time-remaining text in the end of the `embed_descri`. In `<'%Y-%M-%D %H:%M:%S'>` every %-"letters" is interpreted by Daenil as:
|Letter|Type of value|Example
|:-:|-|:-:|
|`%Y`|Year, mandatory to be equal or bigger of the current year.|2020|
|`%M`|Months, mandatory to be between 1-12.|6|
|`%D`|Days, mandatory to be between 1-31.|16|
|`%H`|Hours, mandatory to be between 1-24.|12|
|`%M`|Minutes, mandatory to be between 1-60.|30|
|`%S`|Seconds, mandatory to be between 1-60.|45|

Considering this table, here is an example to set up a countdown: 2021-5-8 8:16:41

## `embed_color <hex>`
Defines the color of the left side-line of the embed.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696981816414044210/unknown.png)

 `<hex>` is expressed as a six-digit combination of numbers and letters that can be interpreted as a color. This table has exemples with such values:
> ![](https://carlaukblog.files.wordpress.com/2014/10/screen-shot-2014-10-09-at-14-43-28.png)

## `embed_image <url>`
It inserts an indicated image, at the bottom of the embed. `<url>` **has** to be an image internet address, urls to Tumblr pages won't work, for example. Type and size of the image do not matter.
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696984392157102080/unknown.png)