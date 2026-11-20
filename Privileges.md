# --privilege | -P
<table>
<thead>
<tr>
<th>Command</th>
<th>Description</th>
</tr>
</thead>
<tbody>

<tr></tr>
<tr>
<td>

```bash
CTCT.sh --privilege
OR
```bash

```

</td>
<td>Add binary you want to be able to run all commands with sudo and exit</td>
</tr>

</tbody>
</table>

You can either use this command to add a command or to add a command below line <>. Use double quotes.

## Usage
```bash
CTCT.sh --privilege <command>
```

## Choosing your privileges
CTCT.sh by defaults comes with commands that you can safely use sudo with and not comprise the effectiveness of CTCT. 
However, to get more personal binaries to not interrupt your daily life, do the following steps:

## What privileges should I have?
These steps will look through your history to find the commands you most used sudo on
1. Run the following command. If it says `history off`, you can't continue with these steps.
```bash
set -o | grep history
```
2. Run the following command. Take note of what column the commands show up in.
See the example. 
```bash
history
```
For example, mine does the following:
```bash
...
42889  2026-10-12 21:52:10 soffice --convert-to pdf *.docx
42890  2026-10-12 21:59:56 pdfgrep white *pdf
...
```
In my example, each column represents the following

1. the command number
2. the date the command was run
3. the time the command was run
4. what we are interested in. It is the column that the first word of a command is in.

You can confirm by running the following command where Z is the column you think has the first word of a command.
```bash
history | awk '{print $Z}' ```
3. Once you know the column that has the first word of the column, set the number to the variable `commandColumn`:
```bash
commandColumn=Z
```
4. Then run the following command
```bash
history | awk -v commandColumn="$commandColumn" -v commandColumnPlusOne="$((commandColumn + 1))" '$commandColumn == "sudo" {print $commandColumnPlusOne}' | sort | uniq -c | sort -nr
```
Whatever commands show up, run `CTCT.sh -P <command>` on them

## **WAIT!**
Don't just add any command. Some commands SHOULD NOT be in there because it makes it easy to bypass CTCT.sh
<!-- Add in the fAQ why i wouldn't just create a list of binaries to not allow to be in binaries_to_allow. -->
Here are types of commands to not add:
1. Any command that can even remotely give you access to a root shell
(eg: vi, vim, nvim, nano, awk, sed, bash, zsh, etc)
2. Any command that can disable the service
(eg: chattr, systemctl)

THIS IS NOT an extensive list. You must use your own judgement on what commands to allow and not allow. These are just general guidelines that you can check a command against before seeing if you should run `CTCT.sh -P <command>`.

