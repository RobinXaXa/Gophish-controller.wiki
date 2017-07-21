Here, we must choose the mode of distribution of the different parameters in the campaigns. There are three different modes:
- Manual: for each campaign you will have to select by hand the sender, the template, the garage page and its name

- Auto: Campaigns will be created automatically by selecting the random parameters in those that exist

- Tag: Improved automatic distribution function, it allows to link the senders and the templates of mails thanks to a tag.
When creating the campaign, the script will retrieve the tag (first word) of the selected group. We will then retrieve all the templates and senders that have the same tag.
The script will then choose a template to use randomly. A check is performed so that the script does not select the same tempte twice in a row.
Finally, the program will retrieve a second tag (the second word in the name of the template) that will be used to associate the good sender to the template.
**Be Careful**, this mode imposes a rigorous nomenclature of groups, templates and senders .

Here is a more concrete example:
- Group: [VIP] Group 1

- Tempaltes: [VIP] DIGISEND Invoice; [VIP] DIGISEND Link; [ALL] TEST mail1; [VIP] MABOUTIQUE mail2

- Senders : [VIP] DIGISEND; [VIP] MABOUTIQUE; [ALL] DIGISEND

The tag of the selected group is [VIP]
The script created a pannel of the senders and templates usable for this group:

- TemplatePanel: [VIP] DIGISEND Invoice; [VIP] DIGISEND Link; [VIP] MABOUTIQUE mail2
- EmetPanel: [VIP] DIGISEND; [VIP] MABOUTIQUE

We are at the creation of the first campaign, the verification of the last template used returns us OK
The randomly selected template is:
[VIP] DIGISEND Invoice

The second tag, corresponding to the sender is DIGISEND.
The script then searches for the DIGISEND tag in the sender panel and chooses the sender:
[VIP] DIGISEND