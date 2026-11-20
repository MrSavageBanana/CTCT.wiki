# --blocklist | -b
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
CTCT.sh --blocklist 
```

OR
```bash
CTCT.sh -b
```

</td>
<td>Add a stevenblack blocklist to add to hosts</td>
</tr>

</tbody>
</table>

## Usage
<!-- TODO: Make all instances of stevenblack with a capitalized s and b -->
1. Go to [StevenBlack](https://github.com/StevenBlack/hosts/blob/master/readme.md#list-of-all-hosts-file-variants) host file repository
2. Choose the host file you want in the Host file recipe<!--  Automate finding this label -->
3. right click the respective Raw hosts link and copy the link
4. run the following command 
```bash
CTCT.sh -b <blocklist link>
```
<!-- TODO: I need to be more consistent on whether to run CTCT.sh with bash or without? -->
<!-- I need to add a warning for the commands that will run CTCT main function. That way they don't run with a blocklist but expect that it will save the changes.  -->
> [!WARNING]
> THIS ONLY SETS A VARIABLE
> Running with this flag will also run the main install.

