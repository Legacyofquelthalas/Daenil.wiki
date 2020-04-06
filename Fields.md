![](https://66.media.tumblr.com/2372cd788eefd1ed840eb21079432b8d/46736d4df357d881-59/s2048x3072/e430f098bb8456da5843976ab8e0cf6319dc93f8.png)
### _Fields are a subsection within an embed. They are very simple, working as a listed item inside an embed right after the embed description._

> ![](https://cdn.discordapp.com/attachments/614802509042810890/696542678569189386/unknown.png)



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
> **Alias:** `!fieldrem`, `!fieldremove`, `!fielddelete`

This command deletes a field from an embed. You just need to indicate the embed the field is on, and then the name of the field to be deleted.

Exemple:
> ![](https://cdn.discordapp.com/attachments/614802509042810890/696810614898556959/unknown.png)