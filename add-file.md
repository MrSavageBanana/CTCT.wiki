# --add-file | -F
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
CTCT.sh --add-file 
```

OR
```bash
CTCT.sh -F
```

</td>
<td>

Add a file or directory to be uneditable for some time <br>(see [DURATION](#duration-format) below)

</td>
</tr>

</tbody>
</table>

## Usage
```bash
CTCT.sh --add-file <file:DURATION>
```

**DURATION FORMAT**
<a id="duration-format"></a>
  DURATION uses natural language to specify how long the focus lasts.
  Examples:
    **'3 min'**           ends the focus in 3 minutes
    **'3 days 2 hours'**  ends the focus in 3 days and 2 hours
    **'3 friday'**        ends the focus 3 fridays from now
    **'sunday'**          ends the focus the next sunday
    **'tomorrow 12am'**   ends the focus at 12:00 AM tomorrow
