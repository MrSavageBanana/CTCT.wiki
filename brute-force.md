# --brute-force | -B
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
CTCT.sh --brute-force
```

OR
```bash
CTCT.sh -B
```

</td>
<td>Attempt to brute-force the GRUB root password hash using Hashcat</td>
</tr>

</tbody>
</table>

## Usage
```bash
CTCT.sh --brute-force
```

> [!WARNING]
> THIS IS EXPERIMENTAL. You will get more reliable results by running hashcat manually.

You'll be prompted for the password length. A mask attack is then run against the hash stored in `/etc/grub.d/40_custom` using `hashcat -m 7200`. 
If a result is found, it's written to `$HOME/cracked_result.txt`.
