There are no definitive winner. It purely random who will be the winner. From resulting data, it can be concluded that there are two resulting game board settings when AIs "decides" to not take another move:

1. Highly populated game board
```
Black score: 7
White score: 15
[[x - o o o o o o x o o o x x x x o - -] 
 [o x x o o o o o x o - o o - o - - o o] 
 [- - - o x - x o x x x x - o o o - - o] 
 [x x x x x - o x x o x o - o o x x x x] 
 [- x o x o - x x x o x o x o x x o - -] 
 [x - o o - x o - x o o o - x x o x o o] 
 [x - - - o x x x x o o - x - - o - o x] 
 [x - - - o - x x - o - - x x x - o o -] 
 [o o o o o - o x x x o x - x - - x o o] 
 [- x o o x x o o x - x x - o o x - o x] 
 [o - o o o o - x x x x x o - o - o o -] 
 [x x x x x o x x - o - o - o - - o x x] 
 [- x - o - x x o x x - o o - o x x - x] 
 [x o o o - x x - o x x x o o - o - o o]
 [x o x o x o x o o - x - x - x x o x -]
 [o - x o - o x x o x o x o - o o - x o]
 [- o - x x o o o o x o - o x x o o o -] 
 [o o x - x - x o - - o x - - - x o - x] 
 [x x - x x - o o - x - - x o o - o o x]]

Black score: 20
White score: 18
[[o - o o o o o o o o - o x x o o o o o]
 [x - o x x x x x o o o o x o o o o - -] 
 [o x o - x x x - - - o x x x o o o o -] 
 [o o x o o x x x x x x o - x - o o - o] 
 [x o x o x x x x o x o o x - o - o x o] 
 [- o x x x - o x o - o x x x o o x - o] 
 [x o - x x o x x o o x x x x - o o x -] 
 [x x o x x o - x o o x x o - - - - o x] 
 [x x x o o x - o o o o x o o x o x o -] 
 [o o o o x x x x o o - o x o o x - x o] 
 [o - x o o o x x - o x x x o o x o - x] 
 [x - - o x - x x o x x x - x x x o x x] 
 [x o x x x o x x x o - - x x x - x - x] 
 [x x o o o o x x x - o o x x x x x - x] 
 [x x o o o - o - x x x x o o x o x x -] 
 [o o o o o o x x - x o o o o o o x o x] 
 [x x x x o x - x x o o o - x o o o - x] 
 [x x o - x x x x - o o - o o o o o o x] 
 [x x x x - o x o o - o o x - o o o o x]]
```

2. Sparsely populated game board

```
Black score: 2
White score: 2
[[o - - - o - - o x - o - x o - x x o -]
 [x o - - - - o - - o - - - - x x o o o] 
 [x - x x x o x - - o - x x o o x - x x] 
 [- x o x - o - o - - o o - o x - - - o] 
 [o - - - o o x o x - - x o o - o x o o] 
 [- o x x o x o - o x x - - o - x - x x] 
 [- x - x x x - x - - - x x - o - x - -] 
 [o x - o - - o x x - - o x x x o x x o] 
 [- - o - - x x x - - x o - - - - - x x] 
 [o o x - - x - - x x - - o - o - - - o] 
 [o x o x - x - - o - o x - o - o x - x] 
 [- - - x - - o - - o - - o - x x o o o] 
 [x o - - x - o o x - x - x - - - x o x]
 [x o o o x x o x o - o o - - o x - x -] 
 [x x - x o x o x x x o x - o o x x x -] 
 [x o x - - o o o - - o - - - - o x - -] 
 [x o - - o x - - x - - o - o x - - - x] 
 [- - o o x x x x x - o o - - - - o - o] 
 [o - o - - o - - x - o - o - - o o - o]]

Black score: 7
White score: 4
[[o x o o x - x - x - x - o - o - o - o]
 [o - x - x - x x x o o o o - - - - x o] 
 [x - o o - x o o - - x o o x - x - - o] 
 [- - o - o - o - - - x - x o x - - o -] 
 [x - - x x x x x o x - o - o o - x - o] 
 [x - o o o o - x - x x o - - - - - - -] 
 [- - o - - x o x - o - o x x - x - o -] 
 [- x - o - o - x o - x - - x x o x o -] 
 [- o o - x - o x o - x - o x x - o o -] 
 [- - o - o - - x x - - - x - x x o x -] 
 [o o - - x - o o x - x o - x x x - o -] 
 [x - o - x x o - - o x - o - x o x x o] 
 [o o - - o o o o - - x o - - o o o x o] 
 [- o o x - - o - - x x x - - x - x o -] 
 [- o x x x o o o x - x - x - - - o - -] 
 [- x - o x x - - - x x o - x x o x - o]
 [- x x - x - o x x - x - - o - x - o -] 
 [o o x - - x x x x - x - o o - - - x o] 
 [o - o o - o - - o x o - - - x o - x -]]
```