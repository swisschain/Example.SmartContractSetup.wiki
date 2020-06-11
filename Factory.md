Smart contract example

```
pragma solidity ^0.5.0;

import "../vasp/VASP.sol";

contract VaspFactory {

    function creatVasp(address owner) external returns(address) {

        VASP vasp = new VASP();

        vasp.initialize(owner);

        return address(vasp);
    }
} 
```

example of migration with link smart contracts together

Deploy factory and builder and after register in builder link to factory

```
module.exports =  async function(deployer, network, accounts) {
  await deployer.deploy(VaspFactory);
  factory = await VaspFactory.deployed();

  await deployer.deploy(VaspBuilder);
  builder = await VaspBuilder.deployed();
  builder.initialize(factory.address);
}
```