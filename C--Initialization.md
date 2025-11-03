Initialization is not straight-forward, here are 5 common forms of initialization:
```
int a; // default-initialization (no initializer)

// traditional initialization forms:
int b = 5; // copy-initialization
int c ( 6 ); // direct-initialization

// modern initialization
int d { 7 }; // direct-list-initialization
int e {}; // value-initialization
```

As of C++17, copy-initialization, direct-initialization, and direct-list-initialization behave identically in most cases.