## Day 4 - Linux continued learning

### What I Learned Today

- `lsblk` → displays the information about the block devices.

- `wc filename.txt` → counts the word and characters in the files

- `tac filename.txt` → displays the text file words in reverse order.

- `od -b filename.txt` → shows the information of the file in the octal form

- `od -tx1 filename.txt` → shows the information of the file in the hexadecimal form

- `od -c filename.txt` → shows the information of the file in the American Standard format.

- `sleep 20` → holds the terminal for 20s

- `ufw` → manage the netfilter firewalls

- `ufw app list` → shows the apps profiles in the linux

- `ufw reset` → delete all the rules

- `head -q file1.txt file2.txt`→ Displays content without showing filenames

- `grep cal` → used for filtering, to find the words in the large files( finds the cal)
- `usage for grep`:
    cat filename.txt | grep 'cal' 