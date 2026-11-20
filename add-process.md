# --add-process | -a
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
CTCT.sh --add-process
```

OR
```bash
CTCT.sh -a
```

</td>
<td>

Add a process to be blocked for some time <br>(see [DURATION](#duration-format) below)

</td>
</tr>

</tbody>
</table>

## Usage
```bash
CTCT.sh --add-process <process:DURATION>
```

**DURATION FORMAT**
<a id="duration-format"></a>
  DURATION uses natural language to specify how long the focus lasts.<br>
  Examples:<br>
    **'3 min'**           ends the focus in 3 minutes<br>
    **'3 days 2 hours'**  ends the focus in 3 days and 2 hours<br>
    **'3 friday'**        ends the focus 3 fridays from now<br>
    **'sunday'**          ends the focus the next sunday<br>
    **'tomorrow 12am'**   ends the focus at 12:00 AM tomorrow<br>
