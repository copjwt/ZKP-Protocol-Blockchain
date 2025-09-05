# ZKP Access Control using PLONK + Pedersen Commitment

## Requirements
- circom 0.5.46
- snarkjs 0.7.5
- nodejs

## Setup

1. **Install circomlib**
```
mkdir circomlib 
cd circomlib
git clone https://github.com/iden3/circomlib.git .
```


Precomputed

    #cd in to file then
    node bitify.js

    ## Setup

    mkdir circomlib 
    cd circomlib
    git clone https://github.com/iden3/circomlib.git .

    REM ─── Powers-of-Tau setup ────────────────────────────────────
    cd build
    snarkjs powersoftau new bn128 13 pot13_0000.ptau -v
    snarkjs powersoftau contribute pot13_0000.ptau pot13_final.ptau --name="project" -v
    snarkjs powersoftau prepare phase2 pot13_final.ptau pot13_final_prepared.ptau

    snarkjs groth16 setup access_control.r1cs pot13_final_prepared.ptau access_control_0000.zkey
    snarkjs zkey contribute access_control_0000.zkey access_control_final.zkey --name="1st Contributor" -v
    snarkjs zkey export verificationkey access_control_final.zkey verification_key.json

    REM ─── Witness generation ────────────────────────────────────
    cd access_control_js
    node generate_witness.js access_control.wasm ..\..\input.json witness.wtns

    REM ─── Prove & verify ────────────────────────────────────────
    snarkjs groth16 prove ../access_control_final.zkey witness.wtns proof.json public.json
    snarkjs groth16 verify ../verification_key.json public.json proof.json

    cd..
    snarkjs zkey export solidityverifier access_control_final.zkey verifier.sol 

    For making soliditycalldata use in Remix.etherium.org
    cd access_control_js
    snarkjs zkey export soliditycalldata public.json proof.json 

    //Connect it to Ganache server and put the soliditycalldata into VerifyProof in
    Deploy and Run Transaction

    Download Ganache server at https://archive.trufflesuite.com/ganache/
    Go to https://remix.ethereum.org/
    Upload verifier.sol
    Use compiler 0.8.13 and run verifier.sol
    Go to Deploy & Run Transaction
    Environment : Dev-Ganache Provider
    Connect your ip and ports as same as in your Ganache server
    Select account // in this there is 10 account you can select any of it
    Then click "Deploy"
    In Deploy Contracts you can put the verify proof that you get in line 84 
    After that click call, If the proof is correct it will boolean as True but if
    the proof is wrong it will return as false