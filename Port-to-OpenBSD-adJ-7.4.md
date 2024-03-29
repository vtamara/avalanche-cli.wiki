1. I started porting effort and opened issue at https://github.com/ava-labs/avalanche-cli/issues/1498 with a description of what I did
2. With the course about Precompiled EVM I was able to port other ava-labs tools to OpenBSD-adJ as described at <https://github.com/ava-labs/avalanchego/issues/2782> and with instructions to use at <https://github.com/vtamara/avalanchego/wiki/A-local-environment-in-OpenBSD-adJ-7.4-for-Avalanche>
3. Using the course [Subnet Architecture](https://academy.avax.network/course/subnet-architecture) I resumed the 
   porting effort of `avalanche-cli` using the version v1.4.1 for which in my fork I created the branch `v1.4.1adJ74` and 
   applied the sames techniques I used for other ava-labs tools. With that the following works:
   ```
   git clone -b v1.4.1adJ74 git@github.com:vtamara/avalanche-cli.git
   cd avalanche-cli
   ./scripts/build.sh
   bin/avalanche subnet create martinsSubnet
   ```
   We modified this program to download binaries of subnet-evm from https://github.com/vtamara/subnet-evm however we have
   prepared binaries just for the version 0.5.6 (it is weird that pushing the arrow keys to select the version doesn´t update immidiatly the screen).
   It is also necessary to increase file descriptors limit as we described at https://github.com/vtamara/avalanchego/wiki/A-local-environment-in-OpenBSD-adJ-7.4-for-Avalanche#251-increase-number-of-file-descriptors
   
4. The command `bin/avalanche subnet describe martinsSubnet` also works.
5. It is necessary to clone avalanchego in the right directory and use the right branch:
   ```
   mkdir -p ~/go/src/github.com/ava-labs
   cd ~/go/src/github.com/ava-labs
   git clone git@github.com:vtamara/avalanchego
   cd avalanchego
   git checkout v1.10.11adJ74
   ./scripts/build.sh
   ```
6. However:
   ```
   % bin/avalanche network start                
   Error: failed starting gRPC server process: exec: no command
   ```
   debugging with
   ```
   % bin/avalanche network start --log-level DEBUG
   ```


