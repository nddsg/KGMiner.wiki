## KGMiner Version 2

### Install and compile

```
git clone git@github.com:nddsg/KGMiner.git
cd KGMiner
cmake .
cmake --build .
```

### Run

```
cd bin
./kgserver -e ../example_graph/edges.txt -n ../example_graph/nodes.txt -t ../example_graph/edgetype.txt -w 1 --log info --format pretty
```