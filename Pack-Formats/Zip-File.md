## Synopsis

Input (Zip file contents)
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

Output (Project directory)
```
project-dir/
├── a
├── b
└── sub
    ├── a
    └── b
```