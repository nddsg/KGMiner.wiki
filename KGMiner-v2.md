## KGMiner Version 2

### Install and compile

```
git clone git@github.com:nddsg/KGMiner.git
cd KGMiner
cmake .
cmake --build .
```

### Run
To start the server
```
cd ./bin
./kgserver -e ../example_graph/edges.txt -n ../example_graph/nodes.txt -t ../example_graph/edgetype.txt -w 1 --log info --format pretty
```

open another window and use `socat` to communicate with `kgserver`

```
echo  "{\"cmd\":\"node_cluster\", \"node\" : [1,5], \"vMask\" : 5, \"length\" : 2}" | socat - UNIX-CONNECT:/tmp/kgminer
```


