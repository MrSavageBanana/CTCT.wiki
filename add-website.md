# --add-website | -w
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
CTCT.sh --add-website 
```

OR
```bash
CTCT.sh -w
```

</td>
<td>

Add a website to be blocked for some time <br>(see [DURATION](#duration-format) below)

</td>
</tr>

</tbody>
</table>

## Usage
```bash
CTCT.sh --add-website <website:DURATION>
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

## How to input the website correctly:
1. Choose the website you want to block   
  eg: 
youtube shorts
2. Get the url and open the website
  eg: 
https://www.youtube.com/shorts/shortName
3. remove the 'http<ins>s</ins>://' or the 'http://'
  eg: 
www.youtube.com/shorts/shortName
4. Ensure there is no colons
5. Add a wildcard to remove all suburls. 
  eg: 
www.youtube.com/shorts/*
6. run `CTCT.sh -t` to see how the website looks to CTCT.sh:
  eg:
    ```bash
    www.youtube.com/shorts/shortName
    ```
7. Ensure it matches other then the wildcard of course
  eg: 
    I see that www.youtube.com/shorts/* 
    AND
    www.youtube.com/shorts/shortName
    
    match perfectly
8. Make changes and finalize
  eg: 
    ```bash
    CTCT.sh --add-website 'www.youtube.com/shorts/*:7 days'
    ```
