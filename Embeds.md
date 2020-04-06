![](https://66.media.tumblr.com/2372cd788eefd1ed840eb21079432b8d/46736d4df357d881-59/s2048x3072/e430f098bb8456da5843976ab8e0cf6319dc93f8.png)

# Introduction
Embeds are blocks of organized text, these blocks have the content of their structure completely customisable, and they are very useful to get a collection of information and displaying it friendly on discord. Embeds are also useful to send images on channel, but without having to upload it or send the link on a message. Here is the example of an embed:

![](https://cdn.discordapp.com/attachments/614802509042810890/696512756521762816/unknown.png)

Ranger Daenil can create and manipulate embeds from the Legacy of the Quel'dorei server without the member writing lines of code or leaving discord. 
# Embed Management
## `!embedc embed_call <keyword> [parameter 1] [value 1] (...)`
> **Alias:** `!embedcreate`, `!embed-create`, `!createEmbed`

The `!embedc` command creates a new embed. It, mandatorily, takes a keyword as parameter to serve as a calling to that embed everytime you want to see its content, write `embed_call` before you type the keyword that will call the embed.

Example: 

> ![](https://cdn.discordapp.com/attachments/614802509042810890/696521585947050065/unknown.png)

When calling this command, you can also add all the parameters you want the embed to have. You just need to put the name of the parameter, and then the value following. 

Example: 

> ![](https://cdn.discordapp.com/attachments/614802509042810890/696527016081621042/unknown.png)

To know about those parameters above, like `embed_image`, read the subsection Embed Parameters. You obviously need to note that the only mandatory parameter is the `embed_call <keyword>`, you just add the extra parameters like `embed_descri` or `embed_thumbnail` if you don't want your embed to be an empty standart Legacy of the Quel'dorei embed.

## `!<embed_call> embed_edit [parameter 1] [value 1] (...)`
> **Alias:** *none*

This command is both, if you want to construct an embed giving one parameter after the other, or, if you simply want to correct a previous information on an embed. 

Example, considering there is a `!wiki` embed accessible to you: 
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696535600987373629/unknown.png)

## `!embedr <embed_call>`
> **Alias:** `!embeddel`, `!embedremove`, `!embeddelete`

This command deletes an embed, you just need to send the call of the embed within the `!embedr` command. You don't need to (actually shouldn't) to put the "`!`" prefix in the front of the embed call.
Exemple:

> ![](https://cdn.discordapp.com/attachments/614802509042810890/696537854100111392/unknown.png)

# Fields
## Introduction
Fields are a subsection within an embed. They are very simple, working as a listed item inside an embed right after the embed description. 

Example:
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696542678569189386/unknown.png)

The content signaled in dark blue rectangles is what is known as *fields*, as you see they have a listing property inside an embed. 

## `!fielda <embed_call> <keyword> field_name <text> field_descri <text> [field_line] [True|False]` 
> **Alias:** `fielda`, `fieldadd`, `field-add`, `addField`

With the `!fielda` is the command to add fields to embeds, its parameters: 

| Name  | Description | Example |
| - | - | - |
| `<embed_call>` | Indicates which embed you want to add the field. Always the first word after `!fielda`. | `wiki` |
| `field_name <text>` | Represents the name of the field. It is also used by Daenil to identify the field, as you type the name the of field when you want to indicate the field to be edited/deleted. This parameter also is portrayed in the embed as the title of the field. | `field_name Name of the Field` |
| `field_descri <text>` | This parameter refer to the content of the field. | `field_descri Description of the field. A block of text with content referring, somehow, to the name of the field.` |
| `field_line [True/False]` | Optional parameter, it indicates if you want this field to be put side-by-side with the next field **if** the next field also happens to be a `field_line True` field as well. If not explicitly used, Daenil will consider it ~an act of treason~ `field_line False`.| `field_line True` |

Here is an example of `!fielda`:
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696766127186903070/unknown.png)

## `!fielde <embed_call> <embed_name> [parameter 1] [value 1]`
> **Alias:** `fieldedit`, `field-edit`, `fieldEdit`

To edit a field is very simple, indicate the embed where the field is (`embed_call`), the name of the field to be edited (`embed_name`), and then define which field parameters you want to change in the field, just as if you're going to create one field. 

Exemple: 
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696808626777620501/unknown.png)

## `!fieldr <embed_call> <field_name>`
> **Alias:** `fielde`, `fieldedit`, `field-edit`, `fieldEdit`

This command deletes a field from an embed. You just need to indicate the embed the field is on, and then the name of the field to be deleted.

Exemple:
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696810614898556959/unknown.png)
