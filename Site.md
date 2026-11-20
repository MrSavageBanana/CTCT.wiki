# --site | -S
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
CTCT.sh --site 
```

OR
```bash
CTCT.sh -S
```

</td>
<td>Add site to be blocked</td>
</tr>

</tbody>
</table>

## Usage
1. Choose the url you want to block
  eg: https://www.reddit.com/
2. Extract the domain name
  Remove the http(s)://
    eg: www.reddit.com/
  Remove anything after the slash, including the slash
    eg: www.reddit.com
3. run the following command 
```bash
CTCT.sh -S '0.0.0.0 <website>'
```
  ```bash
  eg: CTCT.sh -S '0.0.0.0 www.reddit.com'
  ```
> [!NOTE]
> The --site flag doesn't read subdomains (eg: www, gist, en, mail, old, etc)
>This means the following command 
>```bash
>CTCT.sh -S '0.0.0.0 old.reddit.com'
>```
>does the same as 
>```bash
>CTCT.sh -S '0.0.0.0 www.reddit.com'
>```

> [!WARNING]
> THIS ONLY SETS A VARIABLE
> Running with this flag will also run the main install.
