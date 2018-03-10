## Synopsis

Input
```
meta/
meta/a.json
meta/sub/
meta/sub/a.json
data/
data/a
data/sub/
data/sub/a
data/sub/b
data/b
```

Output
```
project-dir/
├── a
├── b
└── sub
    ├── a
    └── b
```