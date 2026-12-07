# jampy-releases

![CI Status](https://github.com/dakk/jampy-releases/actions/workflows/ci.yaml/badge.svg)
![MiniFuzz Status](https://github.com/dakk/jampy-releases/actions/workflows/minifuzz.yaml/badge.svg)
![MiniFuzz Status (Docker)](https://github.com/dakk/jampy-releases/actions/workflows/minifuzz_docker.yaml/badge.svg)

<!-- ![Conformance Status](https://github.com/dakk/jampy-releases/actions/workflows/conformance.yaml/badge.svg) -->
<!-- ![Conformance Status (Docker)](https://github.com/dakk/jampy-releases/actions/workflows/conformance_docker.yaml/badge.svg) -->
<!-- ![Conformance Status M1](https://github.com/dakk/jampy-releases/actions/workflows/conformance_m1.yaml/badge.svg) -->
<!-- ![JTV Status](https://github.com/dakk/jampy-releases/actions/workflows/jtv.yaml/badge.svg) -->
<!-- ![JTV Status (Docker)](https://github.com/dakk/jampy-releases/actions/workflows/jtv_docker.yaml/badge.svg) -->
<!-- ![GrayMatter Fuzzer Status (Docker)](https://github.com/dakk/jampy-releases/actions/workflows/graymatter_fuzzer.yaml/badge.svg) -->

This repository contains the jampy node and fuzzer-target for jampy, for different version of the gray paper.
This repository will be integrated in jampy source repository once the project will be public.

## Node

```bash
docker pull ghcr.io/dakk/jampy-node:0.8.1
docker run ghcr.io/dakk/jampy-node:0.8.1
```

```
usage: jampy-node [-h] [--genesis GENESIS] [--validator] [--dev-validator DEV_VALIDATOR] [--host HOST] [--port PORT]
                  [--bootstrap-nodes BOOTSTRAP_NODES] [--rpc-port RPC_PORT] [--rpc-host RPC_HOST] [--rpc-enable] [-v]

JamPy node

options:
  -h, --help            show this help message and exit
  -v, --verbose         increase logging verbosity

chain:
  --genesis GENESIS     genesis chainstate
  --validator           create new blocks
  --dev-validator DEV_VALIDATOR
                        use a dev validator key (0-5)

p2p:
  --host HOST           listen on the specified address (defaults to ::)
  --port PORT           listen on the specified port (defaults to 7070)
  --bootstrap-nodes BOOTSTRAP_NODES
                        comma separated list of bootstrap nodes

rpc:
  --rpc-port RPC_PORT   listen on the specified json rpc port (defaults to 8765)
  --rpc-host RPC_HOST   listen on the specified json rpc host (defaults to localhost)
  --rpc-enable          enable json-rpc api
```


## Target

```bash
docker pull ghcr.io/dakk/jampy-target:0.8.1
docker run ghcr.io/dakk/jampy-target:0.8.1
```

```
usage: jampy-target-0.8.1_x86-64 [-h] [--spec {tiny,full}] [--sock SOCK]
                                 [--data-dir DATA_DIR]
                                 [--log-level {error,warn,info,debug,trace}]
                                 [--version] [--trace] [--trace-pvm]
                                 [--use-llvm-recompiler]

Jampy target

options:
  -h, --help            show this help message and exit
  --spec {tiny,full}    Set chain specs: 'tiny' or 'full' (default: 'tiny' or
                        JAM_FUZZ_SPEC)
  --sock SOCK           Specify the socket file (default:
                        '/tmp/jam_target.sock' or JAM_FUZZ_SOCK_PATH)
  --data-dir DATA_DIR   Specify the data dir (default: '/tmp/jam_fuzz/' or
                        JAM_FUZZ_DATA_PATH)
  --log-level {error,warn,info,debug,trace}
                        Log verbosity: `error`, `warn`, `info`, `debug`,
                        `trace` (default: 'info' or JAM_FUZZ_LOG_LEVEL)
  --version             Print the jampy and jam version and exit
  --trace               Save a log trace on trace.txt
  --trace-pvm           Save a full pvm log trace on trace.txt
  --use-llvm-recompiler Enable the LLVM recompiler (experimental)
```

## Fuzzer

```bash
docker pull ghcr.io/dakk/jampy-fuzzer:0.8.1
docker run ghcr.io/dakk/jampy-fuzzer:0.8.1
```

```
usage: jampy-fuzzer-0.8.1_x86-64 [-h] [--spec {tiny,full}] [--sock SOCK]
                                 [--version] [--seed SEED] [--blocks BLOCKS]
                                 [--mod {fallback,safrole}]
                                 [--single-trace SINGLE_TRACE]

Jampy fuzzer

options:
  -h, --help            show this help message and exit
  --spec {tiny,full}    Set chain specs: 'tiny' or 'full' (default: 'tiny')
  --sock SOCK           Specify the socket file (default:
                        '/tmp/jam_target.sock')
  --version             Print the jampy and jam version and exit
  --seed SEED           Random seed (default: current timestamp)
  --blocks BLOCKS       Number of blocks (default: 10)
  --mod {fallback,safrole}
                        Fuzzer modality between 'fallback' and 'safrole'
                        (default: fallback)
  --single-trace SINGLE_TRACE
                        Send a single trace file to the target in json or
                        binary format (default: none)
```



## About the author

Davide Gessa (dakk(k)*)
- https://twitter.com/dagide
- https://mastodon.social/@dagide 
- https://dakk.github.io/
- https://medium.com/@dakk

View the timestamping of this repo on the [Polkadot blockchain](https://polkadot.subscan.io/account/12iqwZGB2sguEhjFi2ZRuWWixU8mHJnSiP1pwDefqGsBy4rV?tab=extrinsic).

Donate at: 12iqwZGB2sguEhjFi2ZRuWWixU8mHJnSiP1pwDefqGsBy4rV
