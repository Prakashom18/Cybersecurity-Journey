# Bandit Solutions: Level 4 → 6

## Level 4 → 5


```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
# Password:pIwrPrtPN36QITSp3EQaw936yaFoFgAB

cd inhere
ls -a     # shows hidden files
cat .hidden


## Level 5 → 6
ssh bandit5@bandit.labs.overthewire.org -p 2220
# Password:koReBOKuIDDepwhWk7jZC0RTdopnAYKh
cd inhere
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2


## Level 6 → 7
ssh bandit6@bandit.labs.overthewire.org -p 2220

# Password:DXjZPULLxYr17uwoI01bNLQbtFemEgo7

find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
