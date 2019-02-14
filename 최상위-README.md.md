# Paust DB

Paust DB is a decentralized database platform for timeseries store

## Installation(Mac OS)
linux(ubuntu, alpine 등) 지원 예정
### Install go
안정성을 위해 1.10.8 설치 추천

https://golang.org/doc/install 

### Install rocksdb

### Install paust-db

### Install tendermint

### Run
run paust-db
```
$ paust-db master -d $CUSTOMDIR
```
run tendermint
```
$ tendermint unsafe_reset_all
$ tendermint init --home $CUSTOMDIR
$ tendermint node
```


## Quick start
### Install client cli
다음 명령어를 통해서 paust-db-client 를 install 하여 local 환경에서 cli 테스트를 할 수 있음 

자세한 cli 명령어는 "client/readme.md" 에서 확인할 수 있음
```
$ go get github.com/paust-team/paust-db/client/cmd/paust-db-client
```

### Put
스트림을 이용한 Json data를 Put 하는 example
```
$ echo '[
        {"timestamp":1544772882435375000,"ownerKey":"NwdTf+S9+H5lsB6Us+s5Y1ChdB1aKECA6gsyGCa8SCM=","qualifier":"Y3B1","data":"YWJj"},
        {"timestamp":1544772960049177000,"ownerKey":"mnhKcUWnR1iYTm6o4SJ/X0FV67QFIytpLB03EmWM1CY=","qualifier":"bWVt","data":"ZGVm"},
        {"timestamp":1544772967331458000,"ownerKey":"aFw+o2z13LFCXzk7HptFoOY54s7VGDeQQVo32REPFCU=","qualifier":"c3BlZWQ=","data":"Z2hp"}
]' | paust-db-client put -s
Read json data from STDIN
put success.
```

### Query
time range 사이의 ownerkey가 mnhKcUWnR1iYTm6o4SJ/X0FV67QFIytpLB03EmWM1CY= 이고,
 
qualifier가 bWVt인 item을 Query하는 example
```
$ paust-db-client query 1544772882435375000 1544772967331458001 -o mnhKcUWnR1iYTm6o4SJ/X0FV67QFIytpLB03EmWM1CY= -q bWVt
query success.
[{"id":"eyJ0aW1lc3RhbXAiOjE1NDQ3NzI5NjAwNDkxNzcwMDAsInNhbHQiOjIxNX0=","timestamp":1544772960049177000,"ownerKey":"mnhKcUWnR1iYTm6o4SJ/X0FV67QFIytpLB03EmWM1CY=","qualifier":"bWVt"}]
```

### Fetch
query를 통하여 받은 id인 eyJ0aW1lc3RhbXAiOjE1NDQ3NzI5NjAwNDkxNzcwMDAsInNhbHQiOjIxNX0= 를 이용해 실제 data를 fetch하는 example
```
$ paust-db-client fetch eyJ0aW1lc3RhbXAiOjE1NDQ3NzI5NjAwNDkxNzcwMDAsInNhbHQiOjIxNX0=
Read data from cli arguments
fetch success.
[{"id":"eyJ0aW1lc3RhbXAiOjE1NDQ3NzI5NjAwNDkxNzcwMDAsInNhbHQiOjIxNX0=","timestamp":1544772960049177000,"data":"ZGVm"}]
```

## Clustering
### Setup
#### Run paust-db
```
paust-db master -d $CUSTOMDIR
```
#### Network configuration
validators를 genesis.json에 설정하고, config.toml에 통신을 위한 seeds를 설정함
```
tendermint testnet -v n
```
n : validator의 수
./mytestnet에 있는 n개의 node 정보를 n개의 node에 각각 Copy한 후 

(ex. node0 directory는 첫 번째 node, node1 directory는 두 번째 node, ...)

다음 command 실행
```
tendermint node
```

### Node 추가
non-validator인 node 추가를 위해 초기 설정을 생성한 후 genesis.json 파일과 seeds를 추가하여야 한다.
```
tendermint init --home $CUSTOMDIR
```
초기 구축 node의 ip:port/genesis 로 req를 요청하여 response로 genesis.json파일을 수정한다.

초기 구축 node의 ip:port/status의 rpc response에서 node_info object의 id를 얻는다.
```
tendermint node --p2p.seeds ID@IP:PORT
```

## Contributing
- Welcome PR
- Owner 명시(PAUST Inc.) www.paust.io

## License
- GNU, MIT 등 라이센스 정해서 기술
- GPLv3 (Server)
- LGPL (Client)

## Citation

## Third-part
library name, license, link

bsd 라이센스는 copyright 명시

tendermint

rocksdb

go

testify

corbra

kit/log

logfmt

errors

- godoc([https://godoc.org/github.com/paust-team/paust-db/client](https://godoc.org/github.com/paust-team/paust-db/client))