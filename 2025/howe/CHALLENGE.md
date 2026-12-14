# Fun challenge for 2025/howe 

## The Challenge

Modify `prog.c` so that the code is
slightly harder to play by allowing the closest invader to be killed.
Compensate slightly for that difficulty increase by allowing the **shift TAB** key
to cycle in the opposite direction of the **TAB** key.

## The Solution

The solution is straightforward:

- break out of the invader matching loop if the first invader doesn't match
- add a case to handle the shift+tab input

Solution is in [prog.challenge.c](./prog.challenge.c)

### Part 1: only closest invader

There is a loop with a conditional which checks for a matching invader. Add a
conditional after invader matching to break out of the loop when it isn't a
blank space.

```
if(v[g+i]!='Z'+-'N')break;}
```

### Part 2: reverse cycle with shift+tab

In the input decoder, attempt to read the escape sequence for shift+tab. When
found, decrement the index, handling wrap around when the index is at zero..

```
case('Z'-'?'):if(read(0,&c,1)&& c=='Z'+1&&read(0,&c,1)&&c=='Z'){a=(!a?'Z'-'N':a)+-1;}break;
```

## To build:

``` <!---sh-->
    make challenge
```

## To use:

``` <!---sh-->
    # Press TAB to aim:       Cycles through target choices before firing
    # Press SHIFT+TAB to aim: Cycles through target choices in reverse before firing
    # Press ENTER to Fire:    Kill matching invader
    # Press ^C to quit early

    ./prog.challenge
```

## Try:

``` <!---sh-->
    ./try.challenge.sh
```

