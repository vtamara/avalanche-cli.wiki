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
   * We modified this program to download binaries of subnet-evm from <https://github.com/vtamara/subnet-evm> however we have
     prepared binaries just for the version 0.5.6 (it is weird that pushing the arrow keys to select the version doesn´t update immidiatly the screen --forcing to push 12 times the down arrow to get to version 0.5.6). Before downloading it verifies if it is available at `/~/.avalanche-cli/bin/subnet-evm/subnet-evm-v0.5.6/subnet-evm`
   * It is also necessary to increase file descriptors limit as we described at https://github.com/vtamara/avalanchego/wiki/A-local-environment-in-OpenBSD-adJ-7.4-for-Avalanche#251-increase-number-of-file-descriptors
   * We have found very usefule the flag `--log-level DEBUG` and we have added printing of additional information in the sources --we consider slow the compilation process because rebuilds everything with a simple change like adding a `print` or `println`.
4. The command `bin/avalanche subnet describe martinsSubnet` also works.
5. After our changes, to be able to run `bin/avalanche network start` it is necessary to clone avalanchego in the right directory and use the right branch:
     ```
     mkdir -p ~/go/src/github.com/ava-labs
     cd ~/go/src/github.com/ava-labs
     git clone git@github.com:vtamara/avalanchego
     cd avalanchego
     git checkout v1.10.11adJ74
     ./scripts/build.sh
     ```
6. To deploy we experienced in Linux that it was more effective: `bin/avalanche network stop; bin/avalanche subnet deploy martinsSubnet`
   * This copies the binary `~/.avalanche-cli/plugins/qAyxLrxbFLh1MHudbX6DMJs2WxQxuhqKxHs4DAYkg4RU7NXsS` and when the procedure is not completed it mus be removed manually to try again the relaunching: 
     ```
     ./scripts/build.sh
     rm ~/.avalanche-cli/plugins/qAyxLrxbFLh1MHudbX6DMJs2WxQxuhqKxHs4DAYkg4RU7NXsS
     bin/avalanche network stop
     bin/avalanche subnet deploy martinsSubnet --log-level DEBUG
     ```
   * We are experiencing 
     ```
     [03-31|06:24:02.205] INFO ux/output.go:42 Loading stored key "cli-awm-relayer" for relayer ops
     [03-31|06:24:02.214] INFO ux/output.go:42 
     Teleporter Messenger successfully deployed to c-chain (0x253b2784c75e510dD0fF1da844684a1aC0aa5fcf)
     [03-31|06:24:04.260] INFO ux/output.go:42 Teleporter Messenger successfully deployed to c-chain (0x253b2784c75e510dD0fF1da844684a1aC0aa5fcf)
     Error: execution reverted
     ```
     After that no process hears the expected port 9650 and usually redoing the compilation and running will produce a different error:
     ```
     [03-31|05:24:02.374] INFO ux/output.go:42 Deploying Blockchain. Wait until network acknowledges...
     ================================= !!! ================================          
     [03-31|05:24:03.188] INFO ux/output.go:42 ================================= !!! ================================                                                
     Found some error strings in the logs, check these for possible causes:                                                                                          
     [03-31|05:24:03.188] INFO ux/output.go:42 Found some error strings in the logs, check these for possible causes:  
     ----------------------------------------------------------------------                                                                                          
     [03-31|05:24:03.188] INFO ux/output.go:42 ----------------------------------------------------------------------                                                
     -- Found error logs in file at path /home/vtamara/.avalanche-     cli/runs/network_20240331_052355/node1/logs/2hUcNFYGi4utM7hMnKquuvMd5C1XPYZC5sKNww73dELmhtCu4M.log:
     [03-31|05:24:03.188] INFO ux/output.go:42 -- Found error logs in file at path /home/vtamara/.avalanche-     cli/runs/network_20240331_052355/node1/logs/2hUcNFYGi4utM7hMnKquuvMd5C1XPYZC5sKNww73dELmhtCu4M.log:

     WARN [03-31|05:24:03.056] <2hUcNFYGi4utM7hMnKquuvMd5C1XPYZC5sKNww73dELmhtCu4M Chain> github.com/ava-labs/subnet-evm/core/rawdb/accessors_metadata.go:131: Error reading unclean shutdown markers error="not found"
     [03-31|05:24:03.188] INFO ux/output.go:42 WARN [03-31|05:24:03.056] <2hUcNFYGi4utM7hMnKquuvMd5C1XPYZC5sKNww73dELmhtCu4M Chain> github.com/ava-labs/subnet-evm/core/rawdb/accessors_metadata.go:131: Error reading unclean shutdown markers error="not found"
     ...
     -- Found error logs in file at path /home/vtamara/.avalanche-cli/runs/server_20240331_052354/avalanche-cli-backend.log:                                         
     [03-31|05:24:03.238] INFO ux/output.go:42 -- Found error logs in file at path /home/vtamara/.avalanche-cli/runs/server_20240331_052354/avalanche-cli-backend.log:                                                                                                                                                               
                                                                                                                                                                
     [03-31|05:24:03.041] ERROR server/server.go:506 failed to create blockchains {"error": "failure to register blockchain alias martinsSubnet on node node4: failed to decode client response: there is no ID with alias: 2hUcNFYGi4utM7hMnKquuvMd5C1XPYZC5sKNww73dELmhtCu4M"}                                                     
     [03-31|05:24:03.238] INFO ux/output.go:42 [03-31|05:24:03.041] ERROR server/server.go:506 failed to create blockchains {"error": "failure to register blockchain alias martinsSubnet on node node4: failed to decode client response: there is no ID with alias: 2hUcNFYGi4utM7hMnKquuvMd5C1XPYZC5sKNww73dELmhtCu4M"}           
     ----------------------------------------------------------------------                                                                                          
     [03-31|05:24:03.238] INFO ux/output.go:42 ----------------------------------------------------------------------                                                
                                                                                                                                                                
     ================!!! end of errors in logs !!! ========================                                                                                          
     [03-31|05:24:03.238] INFO ux/output.go:42 ================!!! end of errors in logs !!! ========================                                                
     Error: failed to deploy blockchain: rpc error: code = Unknown desc = failure to register blockchain alias martinsSubnet on node node4: failed to decode client response: there is no ID with alias: 2hUcNFYGi4utM7hMnKquuvMd5C1XPYZC5sKNww73dELmhtCu4M
     ```
     that disapears by rebooting.

----

Trying to solve, we added several lines of debuggin information to avalanche-cli and we will make our attempt to describe the flow here:


It seems it iw working even when an error message is presented in this way:

1. Erasing the plugins directory requires creating the subnet again because in that operation subnet-evm is downloaded and builds the plugin in the right location.

2. It worked to do `start network`  and after `subnet deploy` although it presents an error messages it worked.
