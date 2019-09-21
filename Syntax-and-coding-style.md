## A tiny taste of the language

Some comments
``` cpp
// Simple one line comment
/* Multi line comment */
/* A strange /* nested */ comment */ 
```
Some constants
``` cpp
RED::0x04586;
PI::3.14;
PLAYER::"Unnamed";
```

Some variables
``` cpp
counter : int;
mode := 10;
area : float = r * r * PI;
```

Some procedure
``` cpp
main_loop(){
  while 1 {
    get_user_input();
    simulate();
    render();
    post_process();
  }
}

do_something :: (what: string){
  printf("I'm doing: %", what); 
}
```

Some functions
``` cpp
square :: (val: float) -> float {
  return val * val;
}
circle_area:: (radious: float) -> float {
  return radious * radious * PI;
}
```

Some aggregated data types variables
``` cpp
struct {
}


```


