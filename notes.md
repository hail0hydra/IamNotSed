### Basic find and replace

- below command finds and replaces `first occurence` in each line

```
#syntax: sed 's/oldtext/newtext/' file

sed 's/#/POP /' pacman.conf
```

- other simple examples are:


```
echo Sunday | sed 's/day/night/'
```

<br>

- by first occurence I mean sed is line oriented. run the below command on [sample.file](./sample.file)

```
sed 's/one/ONE/' sample.file
```


<br>
<br>


### Delimitter

- By default the delimitter is `/` in sed, but we can also use `|` with quotes if we want to include strings with **/**.


```
echo Sunday | sed 's|day|night|'
```

- actually you can use any character as delimiter.

<br>

### Why `s` ??

- I had doubt why we use "**s**/old/new"??. Actually **s** stands for **SUBSTITUTE**

<br>
<br>


### Using `&` as the matched string

- we can use `&` to repeat the matched strning

- lets say any number we find, we want to wrap it around `[]`.

```
sed 's/[0-9]/(&)/' pacman.conf
