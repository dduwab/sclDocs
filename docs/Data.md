# Data Structures in SCL
There are two types of data structures in SCL: Lists of values, lists of letters, and key/value pairs.

## Data Lists
Lists let you keep a set of values that you can access in loops. There are many special commands that help you go through a list.

```
create data from list as MyList
set
  “yellow” “red” “blue”
End
```

- **where source=getsavedata({string})** will retrieve the data from localstorage based on the key name given in {string}. This enables game state saving between plays. To initial store the data to local storage, see **savedata** below.

## Data Letter
Letter can be pulled individual out of strings in cases where you want to treat each letter as a data value.
```
var LASTWORD="dude"
create data from letters as WordBits
set
  "Welcome" "Everyone" "and you" LASTWORD 
end
```
When processing letters, no distinction is made between words. Every value in the example above is combined into a single long string and processed letter by letter that way. Like so: "WelcomeEveryoneand youdude" - if you want spaces, add " them yourself "

> [!NOTE]
> Try out code samples at https://canvaslanguage.com/studio/github-examples.
> Paste the code samples into the box under that "Advanced" tab,
> then push the "Rec" button to view the animation.

## Data Pairs
Key/value pairs let you access values using a 'key' name that you give the value. This is a convenient way to store and retrieve data that is used through-out your program. 

```
/*
If testing this in the studio, you won't see anything on the canvas. Instead scroll down to see log messages on the bottom left side of the page.
*/
create data from pairs as MyPairs
  set
    x=100 y=222 z="hi there"
end

create routine as Start
  log(data.MyPairs.x)
  log(data.MyPairs.y)

  log(data.MyPairs.z)
  var data.MyPairs.y=333
  log(data.MyPairs.y)
  update data MyPairs set y=444
  log(data.MyPairs.y)
  var data.MyPairs.y=999
  log(data.MyPairs.y)
end
```

## List Processing
List processing is done inside routines with these commands in this format:
  **data.{NAME}.{command}**

- **data.LISTNAME.current** returns the current value
  - ```update sprite Dog where x=data.MyList.current```
- **data.LISTNAME.next** returns the next value in the list
  - ```var nextVal=data.MyList.next```
- **data.LISTNAME.prev** returns the previous value in the list
  - ```var prevVal=data.MyList.prev```
- **data.LISTNAME.select** returns a random value from the list
  - ```update var curId set=data.Ids.select```
- **data.LISTNAME.pluck** returns a random value from the list, and will not retrieve that value again. Use “update data MyList renew” to reset the list and pluck it again.
   - ```var nextCard=data.CardDeck.pluck```
- **data.LISTNAME.tofirst** move the pointer back to the first item in the list. When you move through a list using data..next, a pointer tracks where you are. To return to the start of the list, use tofirst
   - ```update data MyList tofirst```

## Changing Lists
- **data.LISTNAME.push** will add a value at the end of the list.
   - ```update data MyList push dogSprite.x```
- **data.LISTNAME.pop** will remove the value at the end of the list and return it. (ex: update var NAME set data.LISTNAME.pop) fush will add a value to the beginning of the list.
   - ```update sprite _sprite where angle=data.MyAngles.pop```
- **data.LISTNAME.fop** will remove the value from the beginning of the list and return it.
   - ```update sprite _clone where angle=data.MyAngles.fop```
- **remove** will remove the first instance of the given value from the list remove _all will remove all items from the list
   - ```update data MyList remove “red”```
   - ```update data YourList remove _all```
- **reset** will reset the list to its original state (as given by its 'create' statement).
   - ```update data MyList reset```
- **renew** will re-randomize the list. This is useful when using pluck or select
   - ```update data MyList renew```
- **set** will set a particular list item value. The value to change is specified by the position (1-based) that it appears in the list. The first item is number 1. 
   - ```update data MyList set 3=”new value”```

## Saving List Data to Browser Storage
In order to save the state of a game, you can store data to the browser's local storage and retrieve it between game plays.
```
create data from pairs as PairSource
  where source=getsavedata("game data") // load from local storage
end
...
create routine as SaveGame 
	var s=savedata("game data",data.PairSource.json) // a quirk of SCL, the call must be assigned to properly function, thus "var s"
end
```

## Getting List Information
Data also supports some information requests in the form data.LISTNAME.request

- **data.MyList.contains({test value})** returns true if the test value exists in the list. 
```
var result=data.MyList.contains("happy dog")
if (result==true)
  launch Bone
endif
```
- **data.MyList.count** returns the number of items in the list
   - ```var listCount=data.MyList.count```
- **data.MyList.current** returns the current item in the list without changing where you are in the list.
   - ```var currentSprite=data.SpriteList.current```
- **data.MyList.first** returns the value of the first item in the list
   - ```var firstItem=data.MyList.first```
- **data.MyList.fopped** returns the value that was most recently returned using fop. IE: fopped items are items just removed from the front of the list using fop
   - ```get({position in list})``` get the value at the given position in the list (1-based indexing).
```var item7=data.MyList.get(7)```
- **data.MyList.last** returns the value of the last item in the list
   - ```var last=data.MyList.last```
- **data.MyList.popped** returns the value that was most recently returned using pop
   - ```var popped=data.MyList.popped```
- **data.MyList.position** returns a number from 1 to {n} indicating at what position you are in the list as you move through it.
   - ```var pos=data.MyList.position```
- **data.MyList.remaining** returns the number of items left as you move through it
   - ```var firstItem=data.MyList.remaining```

## Calling Routines with Data
You can pass data to routines in two ways: using repeat or by passing the data object as a parameter.
```
/*
If testing this in the studio, you won't see anything on the canvas. Instead scroll down to see log messages on the bottom left side of the page.
*/
create data from list as MyList
set
  "one" "two" "three"
end
create routine as Start
  run routine Go where repeat=data.MyList
end
create routine as Go
  log(data.MyList.next)
end
```

**repeat** will cause Go to be run repeatedly until the end of the data list is reached. Inside the routine, we log the next value to the screen.

**IMPORTANT**: It is vital that you call data.MyList.next inside the routine else your animation will call the same routine forever using the same value from the data object.

### Repeat with Skips
Your data may be structured in blocks, where each line is a data row. In this case, you can call **repeat** with a number to indicate when the next data row begins.
```
create data from list as Pets
set
  Dog Gray 4
  Cat Black 3
  Bird Yellow 15
end
create routine as Start
  run routine Describe where repeat=data.Pets.3
end
create routine as Describe
  log("My "+data.Pets.next+" is "+data.Pets.next+" and "+data.Pets.next+" years old.")
end
/* OUTPUT to console:
My Dog is Gray and 4 years old.
My Cat is Black and 3 years old.
My Bird is Yellow and 15 years old.
*/
```


### Data as Parameter
The second method to pass data to routines is to pass the data object as a parameter. For example:

```
/*
If testing this in the studio, you won't see anything on the canvas. Instead scroll down to see log messages on the bottom left side of the page.
*/
create data from list as MyData set 1 2 3 end
create routine as Start
  MyR(data.MyData)
End
create routine as MyR
  var dataObj=arg.1
  var a=dataObj.next
  var b=dataObj.next
  log(a+","+b)
end
```
In the above example, the data is passed as a parameter and the parameter is assigned to a local var. This makes is available to the routine as a normal(ish) object.

## Setting up levels in SCL
Levels are supported in SCL by assigning data or variables into levels. You then select a level by setting the global level variable. Names for data and variables assigned to different levels have the same name, but different level names. Then when a value is requested by a given name, the value for that level is used. Levels can be names or numbers.

```
/*
If testing this in the studio, you won't see anything on the canvas. Instead scroll down to see log messages on the bottom left side of the page.
*/
create data from list as charNames into Level1
set
  "Sue" "Mary" "Johnny" "Casper"
end
create data from list as charNames into Level2
set
  "Larry" "Steward" "Ann" "Nadine"
end
create var as EastGuy into Level1 where value="ED" end
create var as WestGuy into Level2 where value="STEVE" end

create routine as Start
  set level=Level1
  log(data.charNames.next) // prints "Sue"
  log(EastGuy) // prints "Ed"

  set level=Level2
  log(data.charNames.next) // prints "Larry"
  log(WestGuy) // prints "STEVE"
end
```
