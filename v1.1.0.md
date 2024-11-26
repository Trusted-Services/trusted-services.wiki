# Overview

The release has been tested with with OP-TEE manifest "master:20c364e" with the following
modifications:

* Trusted Services version changed to `v1.1.0_rc0`
* Version of system components:
  * build: 0186a1b
  * buildroot: 6a1f9b3c; tag: 2024.05
  * linux: 0c3836482
  * linux-arm-ffa-user: 885af0d, tag: debugfs-v5.0.2
  * mbedtls: 2ca6c285a0, tag: v3.6.0
  * optee_client: d221676, tag: 4.4.0
  * optee_examples: 378dc0d, tag: 4.4.0
  * optee_os: ba7db6e01 
  * optee_test:  tag: 4.4.0
  * trusted-firmware-a: f2735ebcc, tag: v2.11
  * trusted-services: 83bd53b, tag: v1.1.0_rc0
  * u-boot: 25049ad5, tag: v2024.04

* Version of TS external dependencies:
  * cpputest: e2509761, tag: v3.8
  * dtc: b6910be, tag: v1.6.1
  * firmware-test-builder: 01ab653	
  * libmetal: f252f0e
  * mbedtls: 2ca6c285a0, tag: v3.6.0
  * mbedtls/framework: 750634d3a
  * nanopb: 6cfe48d, tag: nanopb-0.4.8
  * openapm/: 347397d
  * psa-acs: 74dc664
  * qcbor: 56b17bf, tag: v1.0
  * t_cose: fc3a4b2
  * tf-a: 35f4c7295, tag: v2.7.0
  * tztrng/: b58e5ae, tag: 1.0.0

The above dependency configuration can be reproduced using the following manifest file:
```
<?xml version="1.0" encoding="UTF-8"?>
	<manifest>
	  <remote name="arm-gitlab" fetch="https://git.gitlab.arm.com"/>
	  <remote name="github" fetch="https://github.com"/>
	  <remote name="kernel-org" fetch="https://git.kernel.org"/>
	  <remote name="tfo" fetch="https://git.trustedfirmware.org"/>
	  <remote name="u-boot" fetch="https://source.denx.de/u-boot"/>
	  
	  <default remote="github" revision="master"/>
	  
	  <project name="ARM-software/TZ-TRNG.git" path="ts_deps/tztrng" remote="github" revision="refs/tags/1.0.0"/>
	  <project name="ARM-software/psa-arch-tests.git" path="ts_deps/psa-acs" remote="github" revision="74dc6646ff594e131a726a5305aba77bac30eceb"/>
	  <project name="ARMmbed/mbedtls.git" path="ts_deps/mbedtls" remote="github" revision="refs/tags/mbedtls-3.6.0" sync-s="true"/>
	  <project name="Mbed-TLS/mbedtls.git" path="mbedtls" revision="refs/tags/mbedtls-3.6.0"/>
	  <project name="OP-TEE/build.git" path="build" revision="0186a1b2e3d02b519f224d4d31d7367210f3211f">
	    <linkfile src="fvp-psa-sp.mk" dest="build/Makefile"/>
	  </project>
	  <project name="OP-TEE/optee_client.git" path="optee_client" revision="refs/tags/4.4.0"/>
	  <project name="OP-TEE/optee_os.git" path="optee_os" revision="ba7db6e014eceb116bf6f8cebc7d3d2eb149c7d6"/>
	  <project name="OP-TEE/optee_test.git" path="optee_test" revision="refs/tags/4.4.0"/>
	  <project name="OpenAMP/libmetal.git" path="ts_deps/libmetal" remote="github" revision="f252f0e007fbfb8b3a52b1d5901250ddac96baad"/>
	  <project name="OpenAMP/open-amp.git" path="ts_deps/openapm" remote="github" revision="347397decaa43372fc4d00f965640ebde042966d"/>
	  <project name="TF-A/trusted-firmware-a.git" path="trusted-firmware-a" remote="tfo" revision="refs/tags/v2.11" clone-depth="1"/>
	  <project name="TF-A/trusted-firmware-a.git" path="ts_deps/tf-a" remote="tfo" revision="refs/tags/v2.7.0"/>
	  <project name="TS/trusted-services.git" path="trusted-services" remote="tfo" revision="refs/tags/v1.1.0_rc0"/>
	  <project name="buildroot/buildroot.git" path="buildroot" revision="refs/tags/2024.05" clone-depth="1"/>
	  <project name="cpputest/cpputest.git" path="ts_deps/cpputest" remote="github" revision="refs/tags/v3.8"/>
	  <project name="dgibson/dtc" path="ts_deps/dtc" remote="github" revision="refs/tags/v1.6.1"/>
	  <project name="hafnium/hafnium.git" path="hafnium" remote="tfo" revision="a33eca9976006ac9b08ed4afe6260a2e8b9d2b3a" clone-depth="1"/>
	  <project name="laurencelundblade/QCBOR.git" path="ts_deps/qcbor" remote="github" revision="refs/tags/v1.0"/>
	  <project name="laurencelundblade/t_cose.git" path="ts_deps/t_cose" remote="github" revision="fc3a4b2c7196ff582e8242de8bd4a1bc4eec577f"/>
	  <project name="linaro-swg/optee_examples.git" path="optee_examples" revision="refs/tags/4.4.0"/>
	  <project name="linux-arm/linux-trusted-services.git" path="linux-arm-ffa-user" remote="arm-gitlab" revision="refs/tags/debugfs-v5.0.2" clone-depth="1"/>
	  <project name="nanopb/nanopb.git" path="ts_deps/nanopb" remote="github" revision="refs/tags/nanopb-0.4.8"/>
	  <project name="pub/scm/linux/kernel/git/torvalds/linux.git" path="linux" remote="kernel-org" revision="refs/tags/v6.10" clone-depth="1"/>
	  <project name="shared/firmware-test-builder.git" path="ts_deps/firmware-test-builder" remote="tfo" revision="main"/>
	  <project name="u-boot.git" path="u-boot" remote="u-boot" revision="refs/tags/v2024.04" clone-depth="1"/>
	</manifest>
```

# Test configurations

The following set-ups and tests were used for validation.

## b-test

Build testing `opteesp` and `sp` deployments using the [b-test](https://trusted-services.readthedocs.io/en/stable/developer/b-test.html) tool. 

Confirm that the default settings for all SWd deployments compile successfully.

## host-test

Verify TS code executed on the build host.

Build all `linux-pc` deployments and run component test and uint test binaries.

## optee-spmc-test

Verify OP-TEE SPMC on the target platform.

Build an end-to-end integration using `optee/build` and execute relevant tests on the target platform.

make flags:
  ```
  MEASURED_BOOT=n \
  SPMC_TESTS=y \
  TS_SMM_GATEWAY=n \
  TS_UEFI_TESTS=n \
  SP_PACKAGING_METHOD=embedded \
  DEFAULT_SP_CONFIG=default-opteesp
  ```

SP deployment configuration:

  | sp-name | binary format | packaging | notes |
  |---------|---------------|-----------|-------|
  | spm-test sp 1 | elf           | embedded  |       |
  | spm-test sp 2 | elf           | embedded  | Implements ff-a v1.0.      |
  | spm-test sp 3 | elf           | embedded  | Same FF-A service UUID as spm-test sp 4.      |
  | spm-test sp 4 | elf           | embedded  | Same FF-A service UUID as spm-test sp 3.      |

### Tests

#### xtest ff-a SPMC

  Test passed.

  Test log:
  ```
  xtest -t ffa_spmc
  Run test suite with level=0

  TEE test application started over default TEE instance
  ######################################################
  #
  # ffa_spmc
  #
  ######################################################
  
  * ffa_spmc_1001 Test FF-A communication
  o ffa_spmc_1001.1 SP1 comms check
    ffa_spmc_1001.1 OK
  o ffa_spmc_1001.2 Sp2 comms check
    ffa_spmc_1001.2 OK
  o ffa_spmc_1001.3 SP to SP messaging check
    ffa_spmc_1001.3 OK
    ffa_spmc_1001 OK
  
  * ffa_spmc_1002 Test FF-A memory: share memory from Normal World to SP
  o ffa_spmc_1002.1 Test memory set-up
    ffa_spmc_1002.1 OK
  o ffa_spmc_1002.2 Test retrieve memory second time
    ffa_spmc_1002.2 OK
  o ffa_spmc_1002.3 Test accessing memory
    ffa_spmc_1002.3 OK
  o ffa_spmc_1002.4 Test relinquish memory
    ffa_spmc_1002.4 OK
  o ffa_spmc_1002.5 Test incorrect reclaim
    ffa_spmc_1002.5 OK
  o ffa_spmc_1002.6 Test relinquish memory second time
    ffa_spmc_1002.6 OK
  o ffa_spmc_1002.7 Test correct reclaim
    ffa_spmc_1002.7 OK
  o ffa_spmc_1002.8 Test retrieve invalid memory region
    ffa_spmc_1002.8 OK
    ffa_spmc_1002 OK
  
  * ffa_spmc_1003 Test FF-A memory: SP to SP
    ffa_spmc_1003 OK
  
  * ffa_spmc_1004 Test FF-A memory: Access and flags
  o ffa_spmc_1004.1 Test sharing with exc access
    ffa_spmc_1004.1 OK
  o ffa_spmc_1004.2 Test sharing with incorrect access
    ffa_spmc_1004.2 OK
    ffa_spmc_1004 OK
  +-----------------------------------------------------
  Result of testsuite ffa_spmc:
  ffa_spmc_1001 OK
  ffa_spmc_1002 OK
  ffa_spmc_1003 OK
  ffa_spmc_1004 OK
  +-----------------------------------------------------
  39 subtests of which 0 failed
  4 test cases of which 0 failed
  0 test cases were skipped
  TEE test application done!
  ```

## psa-ts-embedded

Verify PSA and non PSA SPs on the target platform.

Build an end-to-end integration using `optee/build` and execute relevant tests on the target platform.

  
make flags:
  ```
  MEASURED_BOOT=y \
  SPMC_TESTS=n \
  TS_SMM_GATEWAY=n \
  TS_UEFI_TESTS=n \
  TS_FW_UPDATE=y \
  SP_PACKAGING_METHOD=embedded \
  DEFAULT_SP_CONFIG=default-opteesp \
  SP_BLOCK_STORAGE_CONFIG=default-sp \
  SP_PSA_ITS_CONFIG=shared-flash-opteesp \
  SP_PSA_PS_CONFIG=shared-flash-opteesp
  ```

SP deployment configuration:

  | sp-name | binary format | packaging | notes |
  |---------|---------------|-----------|-------|
  | psa-its | elf           | embedded  | Uses BLK as storage backend.      |
  | psa-ps  | elf           | embedded  | Uses BLK as storage backend.      |
  | psa-crypto | elf           | embedded  |       |
  | psa-iat | elf           | embedded  |       |
  | logging | elf           | embedded  |       |
  | fwu | elf           | embedded  | RAM buffer backend, full FWU flow is not possible.      |
  | blk | raw-binary           | embedded  |       |

### Tests

#### ts-service-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/ts-service-test -v
  TEST(FwuServiceTests, checkMetadataAccess) - 11588 ms
  TEST(FwuServiceTests, checkImgDirAccess) - 8076 ms
  TEST(PsServiceTests, createAndSetExtended) - 224783 ms
  TEST(PsServiceTests, createAndSet) - 76312 ms
  TEST(PsServiceTests, storeNewItem) - 76491 ms
  TEST(ItsServiceTests, storeNewItem) - 76015 ms
  TEST(AttestationProvisioningTests, provisionedIak) - 39594 ms
  TEST(AttestationProvisioningTests, selfGeneratedIak) - 69634 ms
  TEST(AttestationServiceTests, repeatedOperation) - 8683922 ms
  TEST(AttestationServiceTests, invalidChallengeLen)[   18.821674] arm_tstee arm-ffa-7: invoke_func rpc status: -6
  call():233 failed to invoke command: 22
  - 8291 ms
  TEST(AttestationServiceTests, checkTokenSize) - 92784 ms
  TEST(CryptoKeyDerivationServicePackedcTests, deriveAbort) - 9741 ms
  TEST(CryptoKeyDerivationServicePackedcTests, hkdfDeriveBytes) - 10276 ms
  TEST(CryptoKeyDerivationServicePackedcTests, hkdfDeriveKey) - 10136 ms
  TEST(CryptoMacServicePackedcTests, macAbort) - 8707 ms
  TEST(CryptoMacServicePackedcTests, signAndVerify) - 54560 ms
  TEST(CryptoCipherServicePackedcTests, cipherAbort) - 8498 ms
  TEST(CryptoCipherServicePackedcTests, encryptDecryptRoundtrip) - 32894 ms
  TEST(CryptoHashServicePackedcTests, hashAbort) - 9835 ms
  TEST(CryptoHashServicePackedcTests, hashAndVerify) - 13913 ms
  TEST(CryptoHashServicePackedcTests, calculateHash) - 7365 ms
  TEST(CryptoServicePackedcTests, getUefiPrivAuthVarFingerprint) - 7861 ms
  TEST(CryptoServicePackedcTests, verifyPkcs7Signature) - 142977 ms
  TEST(CryptoServicePackedcTests, generateRandomNumbers) - 18313 ms
  TEST(CryptoServicePackedcTests, asymEncryptDecryptWithSalt) - 1877704 ms
  TEST(CryptoServicePackedcTests, asymEncryptDecrypt) - 6258118 ms
  TEST(CryptoServicePackedcTests, signAndVerifyEat) - 367176 ms
  TEST(CryptoServicePackedcTests, signAndVerifyMessage) - 434301 ms
  TEST(CryptoServicePackedcTests, signAndVerifyHash) - 438126 ms
  TEST(CryptoServicePackedcTests, exportAndImportKeyPair) - 185486 ms
  TEST(CryptoServicePackedcTests, exportPublicKey) - 138645 ms
  TEST(CryptoServicePackedcTests, purgeKey) - 116330 ms
  TEST(CryptoServicePackedcTests, copyKey) - 5175519 ms
  TEST(CryptoServicePackedcTests, generatePersistentKeys) - 216831 ms
  TEST(CryptoServicePackedcTests, generateVolatileKeys) - 69538 ms
  TEST(CryptoServiceProtobufTests, generateRandomNumbers) - 19120 ms
  TEST(CryptoServiceProtobufTests, asymEncryptDecryptWithSalt) - 1951002 ms
  TEST(CryptoServiceProtobufTests, asymEncryptDecrypt) - 6121119 ms
  TEST(CryptoServiceProtobufTests, signAndVerifyMessage) - 438690 ms
  TEST(CryptoServiceProtobufTests, signAndVerifyHash) - 436268 ms
  TEST(CryptoServiceProtobufTests, exportAndImportKeyPair) - 185425 ms
  TEST(CryptoServiceProtobufTests, exportPublicKey) - 138858 ms
  TEST(CryptoServiceProtobufTests, generatePersistentKeys) - 216731 ms
  TEST(CryptoServiceProtobufTests, generateVolatileKeys) - 69634 ms
  TEST(CryptoServiceLimitTests, volatileRsaKeyPairLimit) - 85415645 ms
  TEST(CryptoServiceLimitTests, volatileEccKeyPairLimit) - 2629875 ms

  OK (46 tests, 46 ran, 798 checks, 0 ignored, 0 filtered out, 122618483 ms)
  ```

#### psa-crypto-api-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-crypto-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Crypto Suite
  ******************************************

  TEST: 201 | DESCRIPTION: Testing crypto key management APIs | UT:  psa_crypto_init
  [Info] Executing tests from non-secure
  [Check 1] Test calling crypto functions before psa_crypto_init
  [Check 2] Test psa_crypto_init
  [Check 3] Test multiple psa_crypto_init 

  TEST RESULT: PASSED

  ******************************************

  TEST: 202 | DESCRIPTION: Testing crypto key management APIs | UT: psa_import_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_import_key 16 bytes AES
  [Check 2] Test psa_import_key 24 bytes AES
  [Check 3] Test psa_import_key 32 bytes AES
  [Check 4] Test psa_import_key 2048 RSA public key
  [Check 5] Test psa_import_key with RSA 2048 keypair
  [Check 6] Test psa_import_key with DES 8 bytes key
  [Check 7] Test psa_import_key with Triple DES 2-Key
  [Check 8] Test psa_import_key with Triple DES 3-Key
  [Check 9] Test psa_import_key with EC Public key
  [Check 10] Test psa_import_key with EC keypair
  [Check 11] Test psa_import_key 16 bytes AES with invalid bits
  [Check 12] Test psa_import_key with key data greater than the algorithm size
  [Check 13] Test psa_import_key with incorrect key data size
  [Check 14] Test psa_import_key with invalid key type value

  TEST RESULT: PASSED

  ******************************************

  TEST: 203 | DESCRIPTION: Testing crypto key management APIs | UT: psa_export_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_export_key 16 Byte AES
  [Check 2] Test psa_export_key 24 Byte AES
  [Check 3] Test psa_export_key 32 Byte AES
  [Check 4] Test psa_export_key 2048 RSA public key
  [Check 5] Test psa_export_key with RSA 2048 keypair
  [Check 6] Test psa_export_key with DES 64 bit key
  [Check 7] Test psa_export_key with Triple DES 2-Key
  [Check 8] Test psa_export_key with Triple DES 3-Key
  [Check 9] Test psa_export_key with EC Public key
  [Check 10] Test psa_export_key with EC keypair
  [Check 11] Test psa_export_key with key policy verify
  [Check 12] Test psa_export_key with less buffer size

  TEST RESULT: PASSED

  ******************************************

  TEST: 204 | DESCRIPTION: Testing crypto key management APIs | UT: psa_export_public_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_export_public_key 16 Byte AES
  [Check 2] Test psa_export_public_key 24 Byte AES
  [Check 3] Test psa_export_public_key 32 Byte AES
  [Check 4] Test psa_export_public_key 2048 RSA public key
  [Check 5] Test psa_export_public_key with RSA 2048 keypair
  [Check 6] Test psa_export_public_key with DES 64 bit key
  [Check 7] Test psa_export_public_key with Triple DES 2-Key
  [Check 8] Test psa_export_public_key with Triple DES 3-Key
  [Check 9] Test psa_export_public_key with EC Public key
  [Check 10] Test psa_export_public_key with EC keypair
  [Check 11] Test psa_export_public_key with less buffer size

  TEST RESULT: PASSED

  ******************************************

  TEST: 205 | DESCRIPTION: Testing crypto key management APIs | UT: psa_destroy_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_destroy_key 16 Byte AES
  [Check 2] Test psa_destroy_key 24 Byte AES
  [Check 3] Test psa_destroy_key 32 Byte AES
  [Check 4] Test psa_destroy_key 2048 RSA public key
  [Check 5] Test psa_destroy_key with RSA 2048 keypair
  [Check 6] Test psa_destroy_key with DES 64 bit key
  [Check 7] Test psa_destroy_key with Triple DES 2-Key
  [Check 8] Test psa_destroy_key with Triple DES 3-Key
  [Check 9] Test psa_destroy_key with EC Public key
  [Check 10] Test psa_destroy_key with EC keypair

  TEST RESULT: PASSED

  ******************************************

  TEST: 206 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_compute
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_compute with MD5 algorithm
  [Check 2] Test psa_hash_compute with RIPEMD160 algorithm
  [Check 3] Test psa_hash_compute with SHA1 algorithm
  [Check 4] Test psa_hash_compute with SHA224 algorithm
  [Check 5] Test psa_hash_compute with SHA256 algorithm
  [Check 6] Test psa_hash_compute with SHA384 algorithm
  [Check 7] Test psa_hash_compute with SHA512 algorithm
  [Check 8] Test psa_hash_compute with small buffer size
  [Check 9] Test psa_hash_compute with invalid algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 207 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_compare
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_compare with MD5 algorithm
  [Check 2] Test psa_hash_compare with RIPEMD160 algorithm
  [Check 3] Test psa_hash_compare with SHA1 algorithm
  [Check 4] Test psa_hash_compare with SHA224 algorithm
  [Check 5] Test psa_hash_compare with SHA256 algorithm
  [Check 6] Test psa_hash_compare with SHA384 algorithm
  [Check 7] Test psa_hash_compare with SHA512 algorithm
  [Check 8] Test psa_hash_compare with incorrect hash
  [Check 9] Test psa_hash_compare with incorrect hash length
  [Check 10] Test psa_hash_compare with invalid algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 208 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_setup - ECDH + HKDF-SHA-256
  [Check 2] Test psa_key_derivation_setup - ECDH, unknown KDF
  [Check 3] Test psa_key_derivation_setup - bad key derivation algorithm
  [Check 4] Test psa_key_derivation_setup - Invalid Algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 209 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_input_bytes
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_input_bytes - Step as Info
  [Check 2] Test psa_key_derivation_input_bytes - Step as secret
  [Check 3] Test psa_key_derivation_input_bytes - Step as salt
  [Check 4] Test psa_key_derivation_input_bytes - Step as label
  [Check 5] Test psa_key_derivation_input_bytes - Step as seed
  [Check 6] Test psa_key_derivation_input_bytes - Invalid step

  TEST RESULT: PASSED

  ******************************************

  TEST: 210 | DESCRIPTION: Testing crypto key attributes APIs | UT: psa_key_attributes_set_get
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_attributes_set_get key attributes

  TEST RESULT: PASSED

  ******************************************

  TEST: 211 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_setup with MD5 algorithm
  [Check 2] Test psa_hash_setup with RIPEMD160 algorithm
  [Check 3] Test psa_hash_setup with SHA1 algorithm
  [Check 4] Test psa_hash_setup with SHA224 algorithm
  [Check 5] Test psa_hash_setup with SHA256 algorithm
  [Check 6] Test psa_hash_setup with SHA384 algorithm
  [Check 7] Test psa_hash_setup with SHA512 algorithm
  [Check 8] Test psa_hash_setup with Invalid hash algorithm
  [Check 9] Test psa_hash_setup with Invalid algorithm
  [Check 10] Test psa_hash_setup with CTR algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 212 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_update with MD5 algorithm
  [Check 2] Test psa_hash_update with RIPEMD160 algorithm
  [Check 3] Test psa_hash_update with SHA1 algorithm
  [Check 4] Test psa_hash_update with SHA224 algorithm
  [Check 5] Test psa_hash_update with SHA256 algorithm
  [Check 6] Test psa_hash_update with SHA384 algorithm
  [Check 7] Test psa_hash_update with SHA512 algorithm
  [Check 8] Test psa_hash_update without hash setup
  [Check 9] Test psa_hash_update with completed opertaion handle 

  TEST RESULT: PASSED

  ******************************************

  TEST: 213 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_verify
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_verify with MD5 algorithm
  [Check 2] Test psa_hash_verify with RIPEMD160 algorithm
  [Check 3] Test psa_hash_verify with SHA1 algorithm
  [Check 4] Test psa_hash_verify with SHA224 algorithm
  [Check 5] Test psa_hash_verify with SHA256 algorithm
  [Check 6] Test psa_hash_verify with SHA384 algorithm
  [Check 7] Test psa_hash_verify with SHA512 algorithm
  [Check 8] Test psa_hash_verify with incorrect expected hash
  [Check 9] Test psa_hash_verify with incorrect hash length
  [Check 10] test psa_hash_verify with inactive & invalid operation handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 214 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_finish with MD5 algorithm
  [Check 2] Test psa_hash_finish with RIPEMD160 algorithm
  [Check 3] Test psa_hash_finish with SHA1 algorithm
  [Check 4] Test psa_hash_finish with SHA224 algorithm
  [Check 5] Test psa_hash_finish with SHA256 algorithm
  [Check 6] Test psa_hash_finish with SHA384 algorithm
  [Check 7] Test psa_hash_finish with SHA512 algorithm
  [Check 8] Test psa_hash_finish with invalid hash buffer size
  [Check 9] test psa_hash_finish with inactive operation handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 215 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_abort with MD5 algorithm
  [Check 2] Test psa_hash_abort with RIPEMD160 algorithm
  [Check 3] Test psa_hash_abort with SHA1 algorithm
  [Check 4] Test psa_hash_abort with SHA224 algorithm
  [Check 5] Test psa_hash_abort with SHA256 algorithm
  [Check 6] Test psa_hash_abort with SHA384 algorithm
  [Check 7] Test psa_hash_abort with SHA512 algorithm
  [Check 8] Test psa_hash_finish after calling psa_hash_abort

  TEST RESULT: PASSED

  ******************************************

  TEST: 216 | DESCRIPTION: Testing crypto generator functions APIs | UT: psa_generate_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_generate_key 16 Byte AES
  [Check 2] Test psa_generate_key 24 Byte AES
  [Check 3] Test psa_generate_key 32 Byte AES
  [Check 4] Test psa_generate_key with DES 64 bit key
  [Check 5] Test psa_generate_key with Triple DES 2-Key
  [Check 6] Test psa_generate_key with Triple DES 3-Key
  [Check 7] Test psa_generate_key with RSA 2048 Keypair
  [Check 8] Test psa_generate_key with ECC KeyPair
  [Check 9] Test psa_generate_key with RSA 2048 Public key
  [Check 10] Test psa_generate_key with invalid key type
  [Check 11] Test psa_generate_key with invalid usage flags

  TEST RESULT: PASSED

  ******************************************

  TEST: 217 | DESCRIPTION: Testing crypto generation APIs | UT: psa_generate_random
  [Info] Executing tests from non-secure
  [Check 1] Test psa_generate_random to get 0 Byte data
  [Check 2] Test psa_generate_random to get 16 Byte data
  [Check 3] Test psa_generate_random to get 24 Byte data
  [Check 4] Test psa_generate_random to get 32 Byte data
  [Check 5] Test psa_generate_random to get 64 Byte data
  [Check 6] Test psa_generate_random to get 128 Byte data
  [Check 7] Test psa_generate_random to get 256 Byte data
  [Check 8] Test psa_generate_random to get 512 Byte data
  [Check 9] Test psa_generate_random to get 1000 Byte data

  TEST RESULT: PASSED

  ******************************************

  TEST: 218 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_input_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_input_key 16 Byte Key
  [Check 2] Test psa_key_derivation_input_key with invalid usage
  [Check 3] Test psa_key_derivation_input_key with step as label
  [Check 4] Test psa_key_derivation_input_key with step as info
  [Check 5] Test psa_key_derivation_input_key with step as seed
  [Check 6] Test psa_key_derivation_input_key with step as salt
  [Check 7] Test psa_key_derivation_input_key with key type as AES(not derive)
  [Check 8] Test psa_key_derivation_input_key incorrect key algorithm
  [Check 9] Test psa_key_derivation_input_key with key type as 2048 RSA public key
  [Check 10] Test psa_key_derivation_input_key with key type as RSA 2048 keypair
  [Check 11] Test psa_key_derivation_input_key with zero as step
  [Check 12] Test psa_cipher_decrypt_setup - Invalid key handle
  [Check 13] Test psa_cipher_decrypt_setup - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 219 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_key_agreement
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_key_agreement - ECDH SECP256R1
  [Check 2] Test psa_key_derivation_key_agreement - Invalid step
  [Check 3] Test psa_key_derivation_key_agreement - ECDH SECP384R1
  [Check 4] Test psa_key_derivation_key_agreement - Invalid usage
  [Check 5] Test psa_key_derivation_key_agreement - KDF not a key agreement alg
  [Check 6] Test psa_key_derivation_key_agreement - Public key of different curve
  [Check 7] Test psa_key_derivation_key_agreement - Pub key instead of Prv key
  [Check 8] Test psa_key_derivation_key_agreement - Invalid handle
  [Check 9] Test psa_key_derivation_key_agreement - Zero as handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 220 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_output_bytes
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_output_bytes - HKDF
  [Check 2] Test psa_key_derivation_output_bytes - optional salt
  [Check 3] Test psa_key_derivation_output_bytes - capacity < output_length
  [Check 4] Test psa_key_derivation_output_bytes - missing info
  [Check 5] Test psa_key_derivation_output_bytes - missing salt/secret/info
  [Check 6] Test psa_key_derivation_output_bytes - TLS12_PRF
  [Check 7] Test psa_key_derivation_output_bytes - capacity < output_length
  [Check 8] Test psa_key_derivation_output_bytes - missing seed/secret/label

  TEST RESULT: PASSED

  ******************************************

  TEST: 221 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_output_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_output_key - Key
  [Check 2] Test psa_key_derivation_output_key - Info
  [Check 3] Test psa_key_derivation_output_key - Salt
  [Check 4] Test psa_key_derivation_output_key - Greater Capacity than available
  [Check 5] Test psa_key_derivation_output_key - ECC Public key
  [Check 6] Test psa_key_derivation_output_key -  ECC keypair (wrong key length)
  [Check 7] Test psa_key_derivation_output_key -  RSA Public Key[Check 8] Test psa_key_derivation_output_key -  RSA keypair
  [Check 9] Test psa_key_derivation_output_key - Invalid key size

  TEST RESULT: PASSED

  ******************************************

  TEST: 222 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_abort

  TEST RESULT: PASSED

  ******************************************

  TEST: 223 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_set_get_capacity
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_set_get_capacity - < operation's capacity
  [Check 2] Test psa_key_derivation_set_get_capacity - = operation's capacity
  [Check 3] Test psa_key_derivation_set_get_capacity - > operation's capacity
  [Check 4] Test psa_key_derivation_set_get_capacity - unchanged capacity

  TEST RESULT: PASSED

  ******************************************

  TEST: 224 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_encrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_encrypt - CCM - AES - 13B nonce & 8B add data
  [Check 2] Test psa_aead_encrypt - CCM - AES - 13B nonce & 32B add data
  [Check 3] Test psa_aead_encrypt - CCM - AES - 24 bytes Tag length = 4
  [Check 4] Test psa_aead_encrypt - CCM - AES - Zero additional data
  [Check 5] Test psa_aead_encrypt - CCM - AES - Zero plaintext
  [Check 6] Test psa_aead_encrypt - GCM - AES - 12B nonce & 12B add data
  [Check 7] Test psa_aead_encrypt - Unsupported algorithm
  [Check 8] Test psa_aead_encrypt - Invalid usage flag
  [Check 9] Test psa_aead_encrypt - Invalid ciphertext_size
  [Check 10] Test psa_aead_encrypt - Invalid nonce
  [Check 11] Test psa_aead_encrypt - Invalid tag length 0

  TEST RESULT: PASSED

  ******************************************

  TEST: 225 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_decrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_decrypt - CCM - AES - 13B nonce & 8B add data
  [Check 2] Test psa_aead_decrypt - CCM - AES - 13B nonce & 32B add data
  [Check 3] Test psa_aead_decrypt - CCM - AES - 24 bytes Tag length = 4
  [Check 4] Test psa_aead_decrypt - CCM - AES - Zero additional data
  [Check 5] Test psa_aead_decrypt - CCM - AES - Zero plaintext
  [Check 6] Test psa_aead_decrypt - GCM - AES - 12B nonce & 12B add data
  [Check 7] Test psa_aead_decrypt - Unsupported algorithm
  [Check 8] Test psa_aead_decrypt - Invalid usage flag
  [Check 9] Test psa_aead_decrypt - Invalid plaintext_size
  [Check 10] Test psa_aead_decrypt - Invalid nonce
  [Check 11] Test psa_aead_decrypt - Invalid cihpertext
  [Check 12] Test psa_aead_decrypt - Invalid cihpertext_size
  [Check 13] Test psa_aead_decrypt - Invalid tag length 0

  TEST RESULT: PASSED

  ******************************************

  TEST: 226 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_sign_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_sign_setup - HMAC - SHA256
  [Check 2] Test psa_mac_sign_setup - CMAC - AES
  [Check 3] Test psa_mac_sign_setup - Incompatible HMAC for CMAC
  [Check 4] Test psa_mac_sign_setup - Invalid usage flag
  [Check 5] Test psa_mac_sign_setup - Invalid key type
  [Check 6] Test psa_mac_sign_setup - Truncated MAC too large
  [Check 7] Test psa_mac_sign_setup - Truncated MAC too small
  [Check 8] Test psa_mac_sign_setup - Unknown MAC algorithm
  [Check 9] Test psa_mac_sign_setup - Bad algorithm (not a MAC algorithm)
  [Check 10] Test psa_mac_sign_setup invalid key handle
  [Check 11] Test psa_mac_sign_setup zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 227 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_update - HMAC - SHA256 - 64 Byte
  [Check 2] Test psa_mac_update - CMAC - AES - 16 Byte
  [Check 3] Test psa_mac_update - HMAC - SHA512 - 32 Byte
  [Check 4] Test psa_mac_update - HMAC - SHA512 - Invalid operation state

  TEST RESULT: PASSED

  ******************************************

  TEST: 228 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_sign_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_sign_finish  - HMAC - SHA224
  [Check 2] Test psa_mac_sign_finish  - HMAC - SHA256
  [Check 3] Test psa_mac_sign_finish  - HMAC - SHA512
  [Check 4] Test psa_mac_sign_finish  - HMAC - SHA224 - Truncated 8 Byte
  [Check 5] Test psa_mac_sign_finish  - HMAC - SHA224 - Small output buffer
  [Check 6] Test psa_mac_sign_finish  - HMAC - SHA224 - Invalid operation state
  [Check 7] Test psa_mac_sign_finish  - CMAC - AES

  TEST RESULT: PASSED

  ******************************************

  TEST: 229 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_verify_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_verify_setup - HMAC - SHA256
  [Check 2] Test psa_mac_verify_setup - CMAC - AES
  [Check 3] Test psa_mac_verify_setup - Incompatible HMAC for CMAC
  [Check 4] Test psa_mac_verify_setup - Invalid usage flag
  [Check 5] Test psa_mac_verify_setup - Invalid key type
  [Check 6] Test psa_mac_verify_setup - Truncated MAC too large
  [Check 7] Test psa_mac_verify_setup - Truncated MAC too small
  [Check 8] Test psa_mac_verify_setup - Unknown MAC algorithm
  [Check 9] Test psa_mac_verify_setup - Bad algorithm (not a MAC algorithm)
  [Check 10] Test psa_mac_verify_setup invalid key handle
  [Check 11] Test psa_mac_verify_setup zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 230 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_verify_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_verify_finish - HMAC - SHA224
  [Check 2] Test psa_mac_verify_finish - HMAC - SHA256
  [Check 3] Test psa_mac_verify_finish - HMAC - SHA512
  [Check 4] Test psa_mac_verify_finish - HMAC - SHA224 - Truncated 8 Byte
  [Check 5] Test psa_mac_verify_finish - HMAC - SHA224 - Invalid mac length
  [Check 6] Test psa_mac_verify_finish - HMAC - SHA224 - Invalid expected mac
  [Check 7] Test psa_mac_verify_finish - HMAC - SHA224 - Invalid operation state
  [Check 8] Test psa_mac_verify_finish - CMAC - AES

  TEST RESULT: PASSED

  ******************************************

  TEST: 231 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_abort - HMAC - SHA224
  [Check 2] Test psa_mac_abort - HMAC - SHA224 - Truncated 8 Byte
  [Check 3] Test psa_mac_abort - HMAC - SHA256
  [Check 4] Test psa_mac_abort - HMAC - SHA512
  [Check 5] Test psa_mac_abort - CMAC - AES
  [Check 6] Test psa_mac_sign_finish after calling psa_mac_abort

  TEST RESULT: PASSED

  ******************************************

  TEST: 232 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_encrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_encrypt_setup 16 Byte AES
  [Check 2] Test psa_cipher_encrypt_setup 24 Byte AES
  [Check 3] Test psa_cipher_encrypt_setup 32 Byte AES
  [Check 4] Test psa_cipher_encrypt_setup DES 64 bit key
  [Check 5] Test psa_cipher_encrypt_setup Triple DES 2-Key
  [Check 6] Test psa_cipher_encrypt_setup Triple DES 3-Key
  [Check 7] Test psa_cipher_encrypt_setup 16 Byte raw data
  [Check 8] Test psa_cipher_encrypt_setup - not a cipher algorithm
  [Check 9] Test psa_cipher_encrypt_setup - unknown cipher algorithm
  [Check 10] Test psa_cipher_encrypt_setup - incompatible key ARC4
  [Check 11] Test psa_cipher_encrypt_setup - incorrect usage
  [Check 12] Test psa_cipher_encrypt_setup - RSA public key
  [Check 13] Test psa_cipher_encrypt_setup - RSA keypair
  [Check 14] Test psa_cipher_encrypt_setup - EC Public key
  [Check 15] Test psa_cipher_encrypt_setup - EC keypair
  [Check 16] Test psa_cipher_encrypt_setup - Invalid key handle
  [Check 17] Test psa_cipher_encrypt_setup - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 233 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_decrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_decrypt_setup 16 Byte AES
  [Check 2] Test psa_cipher_decrypt_setup 24 Byte AES
  [Check 3] Test psa_cipher_decrypt_setup 32 Byte AES
  [Check 4] Test psa_cipher_decrypt_setup DES 64 bit key
  [Check 5] Test psa_cipher_decrypt_setup Triple DES 2-Key
  [Check 6] Test psa_cipher_decrypt_setup Triple DES 3-Key
  [Check 7] Test psa_cipher_decrypt_setup 16 Byte raw data
  [Check 8] Test psa_cipher_decrypt_setup - not a cipher algorithm
  [Check 9] Test psa_cipher_decrypt_setup - unknown cipher algorithm
  [Check 10] Test psa_cipher_decrypt_setup - incompatible key ARC4
  [Check 11] Test psa_cipher_decrypt_setup - incorrect usage
  [Check 12] Test psa_cipher_decrypt_setup - RSA public key
  [Check 13] Test psa_cipher_decrypt_setup - RSA keypair
  [Check 14] Test psa_cipher_decrypt_setup - EC Public key
  [Check 15] Test psa_cipher_decrypt_setup - EC keypair
  [Check 16] Test psa_cipher_decrypt_setup - Invalid key handle
  [Check 17] Test psa_cipher_decrypt_setup - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 234 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_generate_iv
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_generate_iv 16 Byte AES
  [Check 2] Test psa_cipher_generate_iv 24 Byte AES
  [Check 3] Test psa_cipher_generate_iv 32 Byte AES
  [Check 4] Test psa_cipher_generate_iv DES 64 bit key
  [Check 5] Test psa_cipher_generate_iv DES 2-Key
  [Check 6] Test psa_cipher_generate_iv DES 3-Key
  [Check 7] Test psa_cipher_generate_iv AES - small iv buffer
  [Check 8] Test psa_cipher_generate_iv DES - small iv buffer

  TEST RESULT: PASSED

  ******************************************

  TEST: 235 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_set_iv
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_set_iv 16 Byte AES
  [Check 2] Test psa_cipher_set_iv 24 Byte AES
  [Check 3] Test psa_cipher_set_iv 32 Byte AES
  [Check 4] Test psa_cipher_set_iv DES 64 bit key
  [Check 5] Test psa_cipher_set_iv DES 2-Key
  [Check 6] Test psa_cipher_set_iv DES 3-Key
  [Check 7] Test psa_cipher_set_iv AES - small iv buffer
  [Check 8] Test psa_cipher_set_iv DES - small iv buffer
  [Check 9] Test psa_cipher_set_iv AES - large iv buffer
  [Check 10] Test psa_cipher_set_iv DES - large iv buffer

  TEST RESULT: PASSED

  ******************************************

  TEST: 236 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_update - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_update - Encrypt - AES CBC_NO_PADDING (Short in)
  [Check 3] Test psa_cipher_update - Encrypt - AES CBC_PKCS7
  [Check 4] Test psa_cipher_update - Encrypt - AES CBC_PKCS7 (Short input)
  [Check 5] Test psa_cipher_update - Encrypt - AES CTR
  [Check 6] Test psa_cipher_update - Encrypt - DES CBC (nopad)
  [Check 7] Test psa_cipher_update - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 8] Test psa_cipher_update - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 9] Test psa_cipher_update - Encrypt - small output buffer size
  [Check 10] Test psa_cipher_update - Decrypt - AES CBC_NO_PADDING
  [Check 11] Test psa_cipher_update - Decrypt - AES CBC_NO_PADDING (Short in)
  [Check 12] Test psa_cipher_update - Decrypt - AES CBC_PKCS7
  [Check 13] Test psa_cipher_update - Decrypt - AES CBC_PKCS7 (Short input)
  [Check 14] Test psa_cipher_update - Decrypt - AES CTR
  [Check 15] Test psa_cipher_update - Decrypt - DES CBC (nopad)
  [Check 16] Test psa_cipher_update - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 17] Test psa_cipher_update - Decrypt - 3-key 3DE -CBC (nopad)
  [Check 18] Test psa_cipher_update - Decrypt - small output buffer size
  [Check 19] Test psa_cipher_update without cipher setup

  TEST RESULT: PASSED

  ******************************************

  TEST: 237 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_finish - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_finish - Encrypt - AES CBC_NO_PADDING (Short in)
  [Check 3] Test psa_cipher_finish - Encrypt - AES CBC_PKCS7
  [Check 4] Test psa_cipher_finish - Encrypt - AES CBC_PKCS7 (Short input)
  [Check 5] Test psa_cipher_finish - Encrypt - AES CTR
  [Check 6] Test psa_cipher_finish - Encrypt - AES CTR (short input)
  [Check 7] Test psa_cipher_finish - Encrypt - DES CBC (nopad)
  [Check 8] Test psa_cipher_finish - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 9] Test psa_cipher_finish - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 10] Test psa_cipher_finish - Encrypt - small output buffer size
  [Check 11] Test psa_cipher_finish - Decrypt - AES CBC_NO_PADDING
  [Check 12] Test psa_cipher_finish - Decrypt - AES CBC_NO_PADDING (Short in)
  [Check 13] Test psa_cipher_update - Decrypt - AES CBC_PKCS7
  [Check 14] Test psa_cipher_finish - Decrypt - AES CBC_PKCS7 (Short input)
  [Check 15] Test psa_cipher_finish - Decrypt - AES CTR
  [Check 16] Test psa_cipher_finish - Decrypt - AES CTR (short input)
  [Check 17] Test psa_cipher_finish - Decrypt - DES CBC (nopad)
  [Check 18] Test psa_cipher_finish - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 19] Test psa_cipher_finish - Decrypt - 3-key 3DE -CBC (nopad)

  TEST RESULT: PASSED

  ******************************************

  TEST: 238 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_abort - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_abort - Encrypt - AES CBC_PKCS7
  [Check 3] Test psa_cipher_abort - Encrypt - AES CTR
  [Check 4] Test psa_cipher_abort - Encrypt - DES CBC (nopad)
  [Check 5] Test psa_cipher_abort - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 6] Test psa_cipher_abort - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 7] Test psa_cipher_abort - Decrypt - AES CBC_NO_PADDING
  [Check 8] Test psa_cipher_abort - Decrypt - AES CBC_PKCS7
  [Check 9] Test psa_cipher_abort - Decrypt - AES CTR
  [Check 10] Test psa_cipher_abort - Decrypt - DES CBC (nopad)
  [Check 11] Test psa_cipher_abort - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 12] Test psa_cipher_abort - Decrypt - 3-key 3DE -CBC (nopad)
  [Check 13] Test psa_cipher_update after psa_cipher_abort should fail

  TEST RESULT: PASSED

  ******************************************

  TEST: 239 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_asymmetric_encrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_asymmetric_encrypt - RSA PKCS1V15
  [Check 2] Test psa_asymmetric_encrypt - RSA KEY_PAIR PKCS1V15
  [Check 3] Test psa_asymmetric_encrypt - RSA OAEP SHA256
  [Check 4] Test psa_asymmetric_encrypt - RSA OAEP SHA256 with label
  [Check 5] Test psa_asymmetric_encrypt - RSA KEY_PAIR OAEP SHA256
  [Check 6] Test psa_asymmetric_encrypt - RSA KEY_PAIR OAEP SHA256 with label
  [Check 7] Test psa_asymmetric_encrypt - Small output buffer
  [Check 8] Test psa_asymmetric_encrypt - Invalid algorithm
  [Check 9] Test psa_asymmetric_encrypt - Invalid key type
  [Check 10] Test psa_asymmetric_encrypt - Invalid usage
  [Check 11] Test psa_asymmetric_encrypt - RSA PKCS1V15 - Salt
  [Check 12] Test psa_asymmetric_encrypt - ECC public key
  [Check 13] Test psa_asymmetric_encrypt - Invalid key handle
  [Check 14] Test psa_asymmetric_encrypt - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 240 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_asymmetric_decrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_asymmetric_decrypt - RSA KEY_PAIR PKCS1V15
  [Check 2] Test psa_asymmetric_decrypt - RSA KEY_PAIR OAEP SHA256
  [Check 3] Test psa_asymmetric_decrypt - RSA KEY_PAIR OAEP SHA256 with label
  [Check 4] Test psa_asymmetric_decrypt - Invalid key type (RSA public key)
  [Check 5] Test psa_asymmetric_decrypt - Small output buffer
  [Check 6] Test psa_asymmetric_decrypt - Invalid algorithm
  [Check 7] Test psa_asymmetric_decrypt - Invalid key type (AES Key)
  [Check 8] Test psa_asymmetric_decrypt - Invalid usage
  [Check 9] Test psa_asymmetric_decrypt - RSA PKCS1V15 - Salt
  [Check 10] Test psa_asymmetric_decrypt - Invalid key handle
  [Check 11] Test psa_asymmetric_decrypt - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 241 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_sign_hash
  [Info] Executing tests from non-secure
  [Check 1] Test psa_sign_hash - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_sign_hash - RSA KEY_PAIR PKCS1V15 SHA-256
  [Check 3] Test psa_sign_hash - ECDSA SECP256R1 SHA-256
  [Check 4] Test psa_sign_hash - Invalid key type (RSA public key)
  [Check 5] Test psa_sign_hash - Small output buffer
  [Check 6] Test psa_sign_hash - Invalid algorithm
  [Check 7] Test psa_sign_hash - Invalid key type (AES Key)
  [Check 8] Test psa_sign_hash - Invalid usage
  [Check 9] Test psa_sign_hash - Wrong hash size
  [Check 10] Test psa_sign_hash - Invalid key handle
  [Check 11] Test psa_sign_hash - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 242 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_verify_hash
  [Info] Executing tests from non-secure
  [Check 1] Test psa_verify_hash - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_verify_hash - RSA KEY_PAIR PKCS1V15 SHA-256
  [Check 3] Test psa_verify_hash - ECDSA KEY_PAIR SECP256R1 SHA-256
  [Check 4] Test psa_verify_hash - EC public key
  [Check 5] Test psa_verify_hash - RSA public key
  [Check 6] Test psa_verify_hash - Small output buffer
  [Check 7] Test psa_verify_hash - Invalid algorithm
  [Check 8] Test psa_verify_hash - Invalid key type (AES Key)
  [Check 9] Test psa_verify_hash - Invalid usage
  [Check 10] Test psa_verify_hash - Wrong hash size
  [Check 11] Test psa_verify_hash - Wrong signature
  [Check 12] Test psa_verify_hash - Wrong signature size
  [Check 13] Test psa_verify_hash - Invalid key handle
  [Check 14] Test psa_verify_hash - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 243 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_raw_key_agreement
  [Info] Executing tests from non-secure
  [Check 1] Test psa_raw_key_agreement - ECDH SECP256R1
  [Check 2] Test psa_raw_key_agreement - Small buffer size
  [Check 3] Test psa_raw_key_agreement - ECDH SECP384R1
  [Check 4] Test psa_raw_key_agreement - Invalid usage
  [Check 5] Test psa_raw_key_agreement - Unknown KDF
  [Check 6] Test psa_raw_key_agreement - Not a key agreement alg
  [Check 7] Test psa_raw_key_agreement - Public key on different curve
  [Check 8] Test psa_raw_key_agreement - Public key instead of private key
  [Check 9] Test psa_raw_key_agreement - Invalid key handle
  [Check 10] Test psa_raw_key_agreement - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 244 | DESCRIPTION: Testing crypto key management APIs | UT: psa_copy_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_copy_key - 2048 RSA public key
  [Check 2] Test psa_copy_key - RSA 2048 keypair
  [Check 3] Test psa_copy_key - Incompatible target policy(source and target)
  [Check 4] Test psa_copy_key - source key with no export usage
  [Check 5] Test psa_copy_key - DES 64 bit key
  [Check 6] Test psa_copy_key - Triple DES 2-Key
  [Check 7] Test psa_copy_key - Triple DES 3-Key
  [Check 8] Test psa_copy_key - EC Public key
  [Check 9] Test psa_copy_key - EC keypair

  TEST RESULT: PASSED

  ******************************************

  TEST: 245 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_clone
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_clone - MD5 algorithm
  [Check 2] Test psa_hash_clone - RIPEMD160 algorithm
  [Check 3] Test psa_hash_clone - SHA1 algorithm
  [Check 4] Test psa_hash_clone - SHA224 algorithm
  [Check 5] Test psa_hash_clone - SHA256 algorithm
  [Check 6] Test psa_hash_clone - SHA384 algorithm
  [Check 7] Test psa_hash_clone - SHA512 algorithm
  [Check 8] Test psa_hash_clone - from an inactive source operation
  [Check 9] Test psa_hash_clone - on an active target operation

  TEST RESULT: PASSED

  ******************************************

  TEST: 246 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_compute
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_compute HMAC SHA 224
  [Check 2] Test psa_mac_compute - Incompactible HMAC for CMAC
  [Check 3] Test psa_mac_compute - Invalid usage
  [Check 4] Test psa_mac_compute - truncated MAC too small
  [Check 5] Test psa_mac_compute - truncated MAC too large
  [Check 6] Test psa_mac_compute - bad algorithm (unknown MAC algorithm)
  [Check 7] Test psa_mac_compute HMAC SHA 256
  [Check 8] Test psa_mac_compute HMAC SHA 512
  [Check 9] Test psa_mac_compute HMAC SHA 224 (truncated to 8 Byte)
  [Check 10] Test psa_mac_compute CMAC AES 128
  [Check 11] Test psa_mac_compute small size buffer
  [Check 12] Test psa_mac_compute - Invalid key type

  TEST RESULT: PASSED

  ******************************************

  TEST: 247 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_verify
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_verify HMAC SHA 224
  [Check 2] Test psa_mac_verify HMAC SHA 256
  [Check 3] Test psa_mac_verify - Incompactible HMAC for CMAC
  [Check 4] Test psa_mac_verify - Invalid usage
  [Check 5] Test psa_mac_verify - Truncated MAC too large
  [Check 6] Test psa_mac_verify - Truncated MAC too small
  [Check 7] Test psa_mac_verify - bad algorithm (unknown MAC algorithm)
  [Check 8] Test psa_mac_verify HMAC SHA 512
  [Check 9] Test psa_mac_verify HMAC SHA 224 (truncated to 8 Byte)
  [Check 10] Test psa_mac_verify CMAC AES 128
  [Check 11] Test psa_mac_verify - Invalid key type
  [Check 12] Test psa_mac_verify small size buffer
  [Check 13] Test psa_mac_verify incorrect expected MAC

  TEST RESULT: PASSED

  ******************************************

  TEST: 248 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_encrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_encrypt - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_encrypt - Encrypt - AES CBC_NO_PADDING (Short input)
  [Check 3] Test psa_cipher_encrypt - Encrypt - AES CBC_PKCS7
  [Check 4] Test psa_cipher_encrypt - Encrypt - AES CBC_PKCS7 (Short input)
  [Check 5] Test psa_cipher_encrypt - Encrypt - AES CTR
  [Check 6] Test psa_cipher_encrypt - Encrypt - AES CTR (short input)
  [Check 7] Test psa_cipher_encrypt - Encrypt - DES CBC (nopad)
  [Check 8] Test psa_cipher_encrypt - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 9] Test psa_cipher_encrypt - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 10] Test psa_cipher_encrypt - small output buffer size
  [Check 11] Test psa_cipher_encrypt - Decrypt - AES CBC_NO_PADDING

  TEST RESULT: PASSED

  ******************************************

  TEST: 249 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_decrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_decrypt - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_decrypt - Decrypt - AES CBC_NO_PADDING
  [Check 3] Test psa_cipher_decrypt - Decrypt - AES CBC_NO_PADDING (Short input)
  [Check 4] Test psa_cipher_decrypt - Decrypt - AES CBC_NO_PADDING
  [Check 5] Test psa_cipher_decrypt - Decrypt - AES CBC_PKCS7
  [Check 6] Test psa_cipher_decrypt - Decrypt - AES CBC_PKCS7 (Short input)
  [Check 7] Test psa_cipher_decrypt - Decrypt - AES CTR
  [Check 8] Test psa_cipher_decrypt - Decrypt - DES CBC (nopad)
  [Check 9] Test psa_cipher_decrypt - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 10] Test psa_cipher_decrypt - 3-key 3DE -CBC (nopad)

  TEST RESULT: PASSED

  ******************************************

  TEST: 250 | DESCRIPTION: Testing crypto key management APIs | UT: psa_sign_message
  [Info] Executing tests from non-secure
  [Check 1] Test psa_sign_message - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_sign_message - ECDSA SECP256R1 SHA-256
  [Check 3] Test psa_sign_message - Invalid key type (RSA public key)
  [Check 4] Test psa_sign_message - Small output buffer
  [Check 5] Test psa_sign_message - Invalid algorithm
  [Check 6] Test psa_sign_message - Invalid key type (AES Key)
  [Check 7] Test psa_sign_message - Invalid usage
  [Check 8] Test psa_sign_message - Mismatch key type and Algorithm
  [Check 9] Test psa_sign_message - Alg mismatch in key and API call
  [Check 10] Test psa_sign_message - Invalid key handle
  [Check 11] Test psa_sign_message - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 251 | DESCRIPTION: Testing crypto key management APIs | UT: psa_verify_message
  [Info] Executing tests from non-secure
  [Check 1] Test psa_verify_message - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_verify_message - RSA Public Key PKCS1V15 RAW
  [Check 3] Test psa_verify_message - RSA KEY_PAIR PKCS1V15 SHA-256
  [Check 4] Test psa_verify_message - ECDSA KEY_PAIR SECP256R1 SHA-256
  [Check 5] Test psa_verify_message - ECDSA Public Key SECP256R1 SHA-256
  [Check 6] Test psa_verify_message - Small output buffer
  [Check 7] Test psa_verify_message - Invalid algorithm
  [Check 8] Test psa_verify_message - Invalid key type (AES Key)
  [Check 9] Test psa_verify_message - Invalid usage
  [Check 10] Test psa_verify_message - Wrong message size
  [Check 11] Test psa_verify_message - Wrong signature
  [Check 12] Test psa_verify_message - Wrong signature size
  [Check 13] Test psa_verify_message - Invalid key handle
  [Check 14] Test psa_verify_message - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 252 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_encrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_encrypt_setup - CCM - AES
  [Check 2] Test psa_aead_encrypt_setup - CCM - AES - Tag length = 4
  [Check 3] Test psa_aead_encrypt_setup - CCM - AES - Mismatched tag length
  [Check 4] Test psa_aead_encrypt_setup - CCM - AES - Default Tag length
  [Check 5] Test psa_aead_encrypt_setup - GCM - AES
  [Check 6] Test psa_aead_encrypt_setup - CCM - DES Invalid key
  [Check 7] Test psa_aead_encrypt_setup - Invalid usage flag

  TEST RESULT: PASSED

  ******************************************

  TEST: 253 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_decrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_decrypt_setup - CCM - AES
  [Check 2] Test psa_aead_decrypt_setup - CCM - AES - Tag length = 4
  [Check 3] Test psa_aead_decrypt_setup - CCM - AES - Mismatched tag length
  [Check 4] Test psa_aead_decrypt_setup - CCM - AES - Default Tag length
  [Check 5] Test psa_aead_decrypt_setup - GCM - AES
  [Check 6] Test psa_aead_decrypt_setup - CCM - DES Invalid key
  [Check 7] Test psa_aead_decrypt_setup - Invalid usage flag

  TEST RESULT: PASSED

  ******************************************

  TEST: 254 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_generate_nonce
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_generate_nonce - CCM
  [Check 2] Test psa_aead_generate_nonce - CCM - Tag length = 4
  [Check 3] Test psa_aead_generate_nonce - CCM - Small buffer size
  [Check 4] Test psa_aead_generate_nonce - CCM - Uninitialized operation
  [Check 5] Test psa_aead_generate_nonce - CCM - Decrypt operation
  [Check 6] Test psa_aead_generate_nonce - GCM
  [Check 7] Test psa_aead_generate_nonce - GCM - Decrypt operation

  TEST RESULT: PASSED

  ******************************************

  TEST: 255 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_set_nonce
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_set_nonce - Encrypt - CCM
  [Check 2] Test psa_aead_set_nonce - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_set_nonce - Encrypt - CCM - Small nonce size
  [Check 4] Test psa_aead_set_nonce - Encrypt - CCM - Large nonce size
  [Check 5] Test psa_aead_set_nonce - Encrypt - CCM - Invalid operation state
  [Check 6] Test psa_aead_set_nonce - Encrypt - GCM
  [Check 7] Test psa_aead_set_nonce - Decrypt - CCM
  [Check 8] Test psa_aead_set_nonce - Decrypt - CCM - Tag length = 4
  [Check 9] Test psa_aead_set_nonce - Decrypt - CCM - Small nonce size
  [Check 10] Test psa_aead_set_nonce - Decrypt - CCM - Large nonce size
  [Check 11] Test psa_aead_set_nonce - Decrypt - CCM - Invalid operation state
  [Check 12] Test psa_aead_set_nonce - Decrypt - GCM

  TEST RESULT: PASSED

  ******************************************

  TEST: 256 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_set_lengths
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_set_lengths - Encrypt - CCM
  [Check 2] Test psa_aead_set_lengths - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_set_lengths - Encrypt - CCM - Zero ad_length
  [Check 4] Test psa_aead_set_lengths - Encrypt - CCM - Zero plaintext_length
  [Check 5] Test psa_aead_set_lengths - Encrypt - CCM - Invalid operation state
  [Check 6] Test psa_aead_set_lengths - Encrypt - GCM
  [Check 7] Test psa_aead_set_lengths - Decrypt - CCM
  [Check 8] Test psa_aead_set_lengths - Decrypt - CCM - Tag length = 4
  [Check 9] Test psa_aead_set_lengths - Decrypt - CCM - Zero ad_length
  [Check 10] Test psa_aead_set_lengths - Decrypt - CCM - Zero plaintext_length
  [Check 11] Test psa_aead_set_lengths - Decrypt - CCM - Invalid operation state
  [Check 12] Test psa_aead_set_lengths - Decrypt - GCM

  TEST RESULT: PASSED

  ******************************************

  TEST: 257 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_update_ad
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_update_ad - Encrypt - CCM
  [Check 2] Test psa_aead_update_ad - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_update_ad - Encrypt - CCM - Zero ad_length
  [Check 4] Test psa_aead_update_ad - Encrypt - CCM - Zero plaintext_length
  [Check 5] Test psa_aead_update_ad - Encrypt - CCM - Invalid operation state
  [Check 6] Test psa_aead_update_ad - Encrypt - CCM - Overflow input length
  [Check 7] Test psa_aead_update_ad - Decrypt - CCM
  [Check 8] Test psa_aead_update_ad - Decrypt - CCM - Tag length = 4
  [Check 9] Test psa_aead_update_ad - Decrypt - CCM - Zero ad_length
  [Check 10] Test psa_aead_update_ad - Decrypt - CCM - Zero plaintext_length
  [Check 11] Test psa_aead_update_ad - Decrypt - CCM - Invalid operation state
  [Check 12] Test psa_aead_update_ad - Decrypt - CCM - Overflow input length

  TEST RESULT: PASSED

  ******************************************

  TEST: 258 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_update - Encrypt - CCM
  [Check 2] Test psa_aead_update - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_update - Encrypt - CCM - Zero ad_length
  [Check 4] Test psa_aead_update - Encrypt - CCM - Zero plaintext_length
  [Check 5] Test psa_aead_update - Encrypt - CCM - Small buffer size
  [Check 6] Test psa_aead_update - Encrypt - CCM - Less add data than specified
  [Check 7] Test psa_aead_update - Encrypt - CCM - Overflow input length
  [Check 8] Test psa_aead_update - Encrypt - CCM - Invalid operation state
  [Check 9] Test psa_aead_update - Decrypt - CCM
  [Check 10] Test psa_aead_update - Decrypt - CCM - Tag length = 4
  [Check 11] Test psa_aead_update - Decrypt - CCM - Zero ad_length
  [Check 12] Test psa_aead_update - Decrypt - CCM - Zero plaintext_length
  [Check 13] Test psa_aead_update - Decrypt - CCM - Small buffer size
  [Check 14] Test psa_aead_update - Decrypt - Less add data than specified
  [Check 15] Test psa_aead_update - Decrypt - CCM - Overflow input length
  [Check 16] Test psa_aead_update - Decrypt - CCM - Invalid operation state

  TEST RESULT: PASSED

  ******************************************

  TEST: 259 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_finish - AES-CCM
  [Check 2] Test psa_aead_finish - AES-CCM 24 bytes Tag length = 4
  [Check 3] Test psa_aead_finish - Small buffer size
  [Check 4] Test psa_aead_finish - Input length is less than plaintext length
  [Check 5] Test psa_aead_finish - GCM - 16B AES - 12B Nonce & 12B additional data

  TEST RESULT: PASSED

  ******************************************

  TEST: 260 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_abort - Encrypt - CCM - AES
  [Check 2] Test psa_aead_abort - Encrypt - GCM - AES
  [Check 3] Test psa_aead_abort - Decrypt - CCM - AES
  [Check 4] Test psa_aead_abort - Decrypt - GCM - AES
  [Check 5] Test psa_aead_abort with all initializations

  TEST RESULT: PASSED

  ******************************************

  TEST: 261 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_verify
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_verify - AES-CCM
  [Check 2] Test psa_aead_verify - AES-CCM 24 bytes Tag length = 4
  [Check 3] Test psa_aead_verify - Small buffer size
  [Check 4] Test psa_aead_verify - Input length is less than plaintext length
  [Check 5] Test psa_aead_verify - GCM - 16B AES - 12B Nounce & 12B addi data

  TEST RESULT: PASSED

  ******************************************

  ************ Crypto Suite Report **********
  TOTAL TESTS     : 61
  TOTAL PASSED    : 61
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 0
  ******************************************

  Entering standby.. 
  ```

#### psa-its-api-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-its-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Storage Suite
  ******************************************

  TEST: 401 | DESCRIPTION: UID not found check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call get API for UID 6 which is not set
  [Check 2] Call get_info API for UID 6 which is not set
  [Check 3] Call remove API for UID 6 which is not set
  [Check 4] Call get API for UID 6 which is removed
  [Check 5] Call get_info API for UID 6 which is removed
  [Check 6] Call remove API for UID 6 which is removed
  Set storage for UID 6
  [Check 7] Call get API for different UID 5
  [Check 8] Call get_info API for different UID 5
  [Check 9] Call remove API for different UID 5

  TEST RESULT: PASSED

  ******************************************

  TEST: 402 | DESCRIPTION: Write once error check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Update the flag of UID 1 with WRITE_ONCE flag
  [Check 2] Try to remove the UID 1 having WRITE_ONCE flag
  [Check 3] Create a new UID 2 with WRITE_ONCE flag
  [Check 4] Try to remove the UID 2 having WRITE_ONCE flag
  [Check 5] Try to change the length of write_once UID 2
  [Check 6] Check UID removal still fails
  [Check 7] Try to change the WRITE_ONCE flag to None for UID 2
  [Check 8] Check UID removal still fails

  TEST RESULT: PASSED

  ******************************************

  TEST: 403 | DESCRIPTION: Insufficient space check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Overload storage space
  UID 13 set failed due to insufficient space
  Remove all registered UIDs
  [Check 2] Overload storage again to verify all previous UID removed
  UID 13 set failed due to insufficient space
  Remove all registered UIDs

  TEST RESULT: PASSED

  ******************************************

  TEST: 404 | DESCRIPTION: Data Consistency check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call set API with reduced length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with default length - TEST_BUFF_SIZE

  TEST RESULT: PASSED

  ******************************************

  TEST: 405 | DESCRIPTION: Success scenarios check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Set UID with data length zero and call storage APIs
  [Check 2] Resetting the length check

  TEST RESULT: PASSED

  ******************************************

  TEST: 406 | DESCRIPTION: Check for storage create flags | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call set API with flag - PSA_STORAGE_FLAG_NONE
  [Check 2] Call set API with flag - PSA_STORAGE_FLAG_NO_CONFIDENTIALITY
  [Check 3] Call set API with flag - PSA_STORAGE_FLAG_NO_REPLAY_PROTECTION

  TEST RESULT: PASSED

  ******************************************

  TEST: 407 | DESCRIPTION: Incorrect Size check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  Create a valid Storage - TEST_BUFF_SIZE/2
  Increase the length of storage - TEST_BUFF_SIZE
  [Check 1] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with old length - TEST_BUFF_SIZE/4
  Decrease the length of storage - TEST_BUFF_SIZE/4
  [Check 3] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 4] Call get API with old length - TEST_BUFF_SIZE
  [Check 5] Call get API with valid length - TEST_BUFF_SIZE/4

  TEST RESULT: PASSED

  ******************************************

  TEST: 408 | DESCRIPTION: Invalid offset check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Try to access data with varying valid offset
  [Check 2] Try to access data with varying invalid offset

  TEST RESULT: PASSED

  ******************************************

  TEST: 409 | DESCRIPTION: Invalid Arguments check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call set API with NULL pointer and data length 0
  [Check 2] Call get API with NULL read buffer and data length 0
  [Check 3] Remove the UID
  [Check 4] Call get_info API to verify UID removed
  [Check 5] Create UID with zero data_len and valid write buffer
  [Check 8] Call get API with NULL read buffer and data length 0
  [Check 9] Increase the length

  TEST RESULT: PASSED

  ******************************************

  TEST: 410 | DESCRIPTION: UID value zero check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Creating storage with UID 0 should fail
  [Check 2] Get_info for UID 0 should fail
  [Check 3] Removing storage with UID 0 should fail

  TEST RESULT: PASSED

  ******************************************

  ************ Storage Suite Report **********
  TOTAL TESTS     : 10
  TOTAL PASSED    : 10
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 0
  ******************************************

  Entering standby.. 
  ```

#### psa-ps-api-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-ps-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Storage Suite
  ******************************************

  TEST: 401 | DESCRIPTION: UID not found check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call get API for UID 6 which is not set
  [Check 2] Call get_info API for UID 6 which is not set
  [Check 3] Call remove API for UID 6 which is not set
  [Check 4] Call get API for UID 6 which is removed
  [Check 5] Call get_info API for UID 6 which is removed
  [Check 6] Call remove API for UID 6 which is removed
  Set storage for UID 6
  [Check 7] Call get API for different UID 5
  [Check 8] Call get_info API for different UID 5
  [Check 9] Call remove API for different UID 5

  TEST RESULT: PASSED

  ******************************************

  TEST: 402 | DESCRIPTION: Write once error check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Update the flag of UID 1 with WRITE_ONCE flag
  [Check 2] Try to remove the UID 1 having WRITE_ONCE flag
  [Check 3] Create a new UID 2 with WRITE_ONCE flag
  [Check 4] Try to remove the UID 2 having WRITE_ONCE flag
  [Check 5] Try to change the length of write_once UID 2
  [Check 6] Check UID removal still fails
  [Check 7] Try to change the WRITE_ONCE flag to None for UID 2
  [Check 8] Check UID removal still fails

  TEST RESULT: PASSED

  ******************************************

  TEST: 403 | DESCRIPTION: Insufficient space check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Overload storage space
  UID 13 set failed due to insufficient space
  Remove all registered UIDs
  [Check 2] Overload storage again to verify all previous UID removed
  UID 13 set failed due to insufficient space
  Remove all registered UIDs

  TEST RESULT: PASSED

  ******************************************

  TEST: 404 | DESCRIPTION: Data Consistency check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set API with reduced length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with default length - TEST_BUFF_SIZE

  TEST RESULT: PASSED

  ******************************************

  TEST: 405 | DESCRIPTION: Success scenarios check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Set UID with data length zero and call storage APIs
  [Check 2] Resetting the length check

  TEST RESULT: PASSED

  ******************************************

  TEST: 406 | DESCRIPTION: Check for storage create flags | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set API with flag - PSA_STORAGE_FLAG_NONE
  [Check 2] Call set API with flag - PSA_STORAGE_FLAG_NO_CONFIDENTIALITY
  [Check 3] Call set API with flag - PSA_STORAGE_FLAG_NO_REPLAY_PROTECTION

  TEST RESULT: PASSED

  ******************************************

  TEST: 407 | DESCRIPTION: Incorrect Size check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  Create a valid Storage - TEST_BUFF_SIZE/2
  Increase the length of storage - TEST_BUFF_SIZE
  [Check 1] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with old length - TEST_BUFF_SIZE/4
  Decrease the length of storage - TEST_BUFF_SIZE/4
  [Check 3] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 4] Call get API with old length - TEST_BUFF_SIZE
  [Check 5] Call get API with valid length - TEST_BUFF_SIZE/4

  TEST RESULT: PASSED

  ******************************************

  TEST: 408 | DESCRIPTION: Invalid offset check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Try to access data with varying valid offset
  [Check 2] Try to access data with varying invalid offset

  TEST RESULT: PASSED

  ******************************************

  TEST: 409 | DESCRIPTION: Invalid Arguments check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set API with NULL pointer and data length 0
  [Check 2] Call get API with NULL read buffer and data length 0
  [Check 3] Remove the UID
  [Check 4] Call get_info API to verify UID removed
  [Check 5] Create UID with zero data_len and valid write buffer
  [Check 8] Call get API with NULL read buffer and data length 0
  [Check 9] Increase the length

  TEST RESULT: PASSED

  ******************************************

  TEST: 410 | DESCRIPTION: UID value zero check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Creating storage with UID 0 should fail
  [Check 2] Get_info for UID 0 should fail
  [Check 3] Removing storage with UID 0 should fail

  TEST RESULT: PASSED

  ******************************************

  TEST: 411 | DESCRIPTION: Optional APIs: UID not found check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set_extended API for UID 5 which is not set
  [Check 2] Call create API with length different than original
  [Check 3] Call create API with flag value different than original
  [Check 4] Call create API with parameters different than original
  [Check 5] Call set_extended API for UID 5 which is removed

  TEST RESULT: PASSED

  ******************************************

  TEST: 412 | DESCRIPTION: Optional APIs: Invalid arguments and offset invalid | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set_extended API with invalid offset + length
  [Check 2] Call set_extended API with invalid offset
  [Check 3] Call set_extended API with offset equals length
  [Check 4] Call set_extended API with invalid offset + length
  [Check 5] Overwrite the whole data with set API
  [Check 6] Call create API with UID 0
  [Check 7] Call set_extended API with UID 0
  [Check 8] Call remove API with UID 0

  TEST RESULT: PASSED

  ******************************************

  TEST: 413 | DESCRIPTION: Set_Extended and Create api : Success | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Create storage using create API for 0 length
  [Check 2] Call set_extended for zero storage length
  [Check 3] Remove the storage
  [Check 4] Valid data written by multiple set_extended
  [Check 5] Overwrite whole data using SET API
  [Check 6] Validate the data using get API
  [Check 7] Call create API for existing UID with same parameters
  [Check 8] Validity of data after create API call
  [Check 9] Remove the UID
  [Check 10] No duplicate entry of UID present

  TEST RESULT: PASSED

  ******************************************

  TEST: 414 | DESCRIPTION: Optional APIs not supported check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests

  TEST RESULT: SKIPPED (Skip Code=0x2b)

  ******************************************

  TEST: 415 | DESCRIPTION: Create API write_once flag value check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call create API with write_once flag

  TEST RESULT: PASSED

  ******************************************

  TEST: 416 | DESCRIPTION: Storage assest capacity modification check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  Optional PS APIs are supported.
  [Check 1] Create API call for existing UID
  [Check 2] Call to set API call for existing UID
  [Check 3] Access old capacity using set_extended API
  [Check 4] Creation of new storage assest
  [Check 5] Create API call for existing UID

  TEST RESULT: PASSED

  ******************************************

  TEST: 417 | DESCRIPTION: Storage assest capacity modification check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  Optional PS APIs are supported.
  [Check 1] Set data in first half of storage
  [Check 2] Set data having gap with existing data 
  [Check 3] Overwrite and extend existing data
  [Check 4] Check the storage attributes

  TEST RESULT: PASSED

  ******************************************

  ************ Storage Suite Report **********
  TOTAL TESTS     : 17
  TOTAL PASSED    : 16
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 1
  ******************************************

  Entering standby.. 

  #echo 
  ```

#### psa-iat-api-test

  Test passed.

  Test log:
  ```
    LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-iat-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Attestation Suite
  ******************************************

  TEST: 601 | DESCRIPTION: Testing attestation initial attestation APIs | UT: psa_initial_attestation
  [Info] Executing tests from non-secure
  [Check 1] Test psa_initial_attestation_get_token with Challenge 32
  [Check 2] Test psa_initial_attestation_get_token with Challenge 48
  [Check 3] Test psa_initial_attestation_get_token with Challenge 64
  [Check 4] Test psa_initial_attestation_get_token with zero challenge size
  [Check 5] Test psa_initial_attestation_get_token with small challenge size
  [Check 6] Test psa_initial_attestation_get_token with invalid challenge size
  [Check 7] Test psa_initial_attestation_get_token with large challenge size
  [  248.643030] arm_tstee arm-ffa-7: invoke_func rpc status: -6
  call():233 failed to invoke command: 22
  [Check 8] Test psa_initial_attestation_get_token with zero as token size
  [Check 9] Test psa_initial_attestation_get_token with small token size
  [Check 10] Test psa_initial_attestation_get_token_size with Challenge 32
  [Check 11] Test psa_initial_attestation_get_token_size with Challenge 48
  [Check 12] Test psa_initial_attestation_get_token_size with Challenge 64
  [Check 13] Test psa_initial_attestation_get_token_size with zero challenge size
  [Check 14] Test psa_initial_attestation_get_token_size with small challenge size
  [Check 15] Test psa_initial_attestation_get_token_size with invalid challenge size
  [Check 16] Test psa_initial_attestation_get_token_size with large challenge size

  TEST RESULT: PASSED

  ******************************************

  ************ Attestation Suite Report **********
  TOTAL TESTS     : 1
  TOTAL PASSED    : 1
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 0
  ******************************************

  Entering standby.. 
  ```

#### ts-demo
  
  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install-btest/arm-linux/bin/ts-demo

  Demonstrates use of trusted services from an application
  ---------------------------------------------------------
  A client requests a set of crypto operations performed by
  the Crypto service.  Key storage for persistent keys is
  provided by the Secure Storage service via the ITS client.

  Generating random bytes length: 1
    Operation successful
    Random bytes: 
      06
  Generating random bytes length: 7
    Operation successful
    Random bytes: 
      7B B1 E7 94 14 B0 7E
  Generating random bytes length: 128
    Operation successful
    Random bytes: 
      0A 51 67 35 0C 1A EB FA
      DF C9 7F D1 1A 1A 9A 24
      11 50 A0 86 57 C5 A9 9C
      5E BE A9 D8 1E 0A 06 4B
      C3 C7 93 73 C5 25 0C 9B
      29 60 53 8B E0 AC 11 56
      FE 7C 72 EF E5 4D 6A D3
      7B 23 A6 9D 62 6D 1E 50
      01 24 CB 6D 3D 4C ED 34
      F7 E9 E2 9A BB E5 66 7D
      F5 C0 3A C0 CC FE C3 B7
      ED FF 9A DC 08 11 2F 4D
      4F 20 AD D5 2F CD 17 1C
      F5 1A DE E9 08 29 E7 2F
      C4 37 62 AD 62 A8 69 E1
      FC 95 DE 4E 1D FE 5F 26
  Generating ECC signing key
    Operation successful
  Signing message: "The quick brown fox" using key: 256
    Operation successful
    Signature bytes: 
      CC 29 A8 23 7E F2 19 84
      52 4E AA 33 1D 85 C7 9C
      59 31 E3 74 C4 39 B2 49
      79 15 EF 28 4C 23 24 E6
      75 78 98 1F 5B 73 6C 23
      3B 1C F6 B7 30 44 DD 00
      7C 77 3C 74 52 BB 7E E8
      06 99 46 F3 53 B8 73 D5
  Verify signature using original message: "The quick brown fox"
    Operation successful
  Verify signature using modified message: "!he quick brown fox"
    Successfully detected modified message
  Signing message: "jumps over the lazy dog" using key: 256
    Operation successful
    Signature bytes: 
      C3 02 6E 28 FF 03 EC 25
      12 F8 CB 04 C0 AC 7C E8
      3A BC DA 04 FE 46 FC 14
      5A 57 E1 DE BC 32 E4 F2
      EF 53 7F 23 10 24 65 2A
      78 AE 57 F4 3D 35 0E 69
      C5 8D 5D 01 31 E7 6E 7E
      02 8D A3 CC 33 6A B5 31
  Verify signature using original message: "jumps over the lazy dog"
    Operation successful
  Verify signature using modified message: "!umps over the lazy dog"
    Successfully detected modified message
  Generating RSA encryption key
    Operation successful
  Encrypt message: "Top secret" using RSA key: 257
    Operation successful
    Encrypted message: 
      58 E4 BA F9 16 BF 4B 7D
      F2 8D 25 F3 A8 62 E8 BF
      B4 53 89 A9 4F 0E 54 FC
      FB C1 18 02 9E DC F2 A7
      CE 17 04 A7 AD 70 40 75
      82 5B EF F0 AD 2D 07 1F
      66 CF 02 C1 5D EB 08 5B
      40 92 93 E8 08 14 B6 43
      FC 38 D7 83 42 2A EF 34
      96 32 D9 DC 9E 2A D5 CF
      FE 19 29 A9 A3 85 D8 24
      58 5A BB EF 9A DC 8F 2F
      D3 18 11 88 CC 89 10 5A
      98 82 81 03 CD 91 CA 29
      8E E2 61 81 CF B9 B5 CA
      DA 79 E1 41 B1 68 2D 47
  Decrypting message using RSA key: 257
    Operation successful
    Decrypted message: "Top secret"
  Exporting public key: 256
    Operation successful
    Public key bytes: 
      04 4D 10 A7 E2 1C 08 63
      46 F6 60 CE A2 FE 42 08
      B1 96 E4 C4 C7 E9 79 0D
      19 7C 54 AB F5 AC F2 A4
      24 63 B3 C7 64 9E C8 52
      69 46 05 07 0B 93 07 86
      B6 B4 D4 F0 29 C9 75 A9
      55 7A E3 AB 47 BD BF E1
      E5
  Destroying signing key: 256
    Operation successful
  Destroying encryption key: 257
    Operation successful

  *** ts-demo was successful ***
  ```

## psa-ts-embedded-pacbti

Verify PSA and non PSA SPs on the target platform with branch protection enabled.

Build an end-to-end integration using `optee/build` and execute relevant tests on the target platform.

make flags:
  ```
  MEASURED_BOOT=y \
  SPMC_TESTS=n \
  TS_SMM_GATEWAY=n \
  TS_UEFI_TESTS=n \
  TS_FW_UPDATE=y \
  SP_PACKAGING_METHOD=embedded \
  DEFAULT_SP_CONFIG=default-opteesp \
  SP_BLOCK_STORAGE_CONFIG=default-sp \
  SP_PSA_ITS_CONFIG=shared-flash-opteesp \
  SP_PSA_PS_CONFIG=shared-flash-opteesp \
  TS_BRANCH_PROTECTION=1
  ```

The SP deployment configuration is the same as for `psa-ts-embedded` configuration.

#### Tests

Executed tests and test output is the same as for the `psa-ts-embedded` configuration.

## psa-ts-fip

Verify PSA and non PSA SPs on the target platform.

Build an end-to-end integration using `optee/build` and execute relevant tests on the target platform.

make flags:
  ```
  MEASURED_BOOT=y \
  SPMC_TESTS=n \
  TS_SMM_GATEWAY=n \
  TS_UEFI_TESTS=n \
  TS_FW_UPDATE=y \
  SP_PACKAGING_METHOD=fip \
  DEFAULT_SP_CONFIG=default-sp \
  SP_BLOCK_STORAGE_CONFIG=default-sp \
  SP_PSA_ITS_CONFIG=default-sp \
  SP_PSA_PS_CONFIG=shared-flash-opteesp
  ```

SP deployment configuration

  | sp-name | binary format | packaging | notes |
  |---------|---------------|-----------|-------|
  | psa-its | raw-binary           | fip  | Uses the RAM buffer storage backend.      |
  | psa-ps  | elf           | fip  | Uses BLK as storage backend.      |
  | psa-crypto | raw-binary           | fip  |       |
  | psa-iat | raw-binary           | fip  |       |
  | logging | raw-binary           | fip  |       |
  | fwu | raw-binary           | fip  | RAM buffer backend, full FWU flow is not possible.      |
  | blk | raw-binary           | fip  |       |

### Tests

#### ts-service-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/ts-service-test -v
  TEST(FwuServiceTests, checkMetadataAccess) - 11588 ms
  TEST(FwuServiceTests, checkImgDirAccess) - 8076 ms
  TEST(PsServiceTests, createAndSetExtended) - 224783 ms
  TEST(PsServiceTests, createAndSet) - 76312 ms
  TEST(PsServiceTests, storeNewItem) - 76491 ms
  TEST(ItsServiceTests, storeNewItem) - 76015 ms
  TEST(AttestationProvisioningTests, provisionedIak) - 39594 ms
  TEST(AttestationProvisioningTests, selfGeneratedIak) - 69634 ms
  TEST(AttestationServiceTests, repeatedOperation) - 8683922 ms
  TEST(AttestationServiceTests, invalidChallengeLen)[   18.821674] arm_tstee arm-ffa-7: invoke_func rpc status: -6
  call():233 failed to invoke command: 22
  - 8291 ms
  TEST(AttestationServiceTests, checkTokenSize) - 92784 ms
  TEST(CryptoKeyDerivationServicePackedcTests, deriveAbort) - 9741 ms
  TEST(CryptoKeyDerivationServicePackedcTests, hkdfDeriveBytes) - 10276 ms
  TEST(CryptoKeyDerivationServicePackedcTests, hkdfDeriveKey) - 10136 ms
  TEST(CryptoMacServicePackedcTests, macAbort) - 8707 ms
  TEST(CryptoMacServicePackedcTests, signAndVerify) - 54560 ms
  TEST(CryptoCipherServicePackedcTests, cipherAbort) - 8498 ms
  TEST(CryptoCipherServicePackedcTests, encryptDecryptRoundtrip) - 32894 ms
  TEST(CryptoHashServicePackedcTests, hashAbort) - 9835 ms
  TEST(CryptoHashServicePackedcTests, hashAndVerify) - 13913 ms
  TEST(CryptoHashServicePackedcTests, calculateHash) - 7365 ms
  TEST(CryptoServicePackedcTests, getUefiPrivAuthVarFingerprint) - 7861 ms
  TEST(CryptoServicePackedcTests, verifyPkcs7Signature) - 142977 ms
  TEST(CryptoServicePackedcTests, generateRandomNumbers) - 18313 ms
  TEST(CryptoServicePackedcTests, asymEncryptDecryptWithSalt) - 1877704 ms
  TEST(CryptoServicePackedcTests, asymEncryptDecrypt) - 6258118 ms
  TEST(CryptoServicePackedcTests, signAndVerifyEat) - 367176 ms
  TEST(CryptoServicePackedcTests, signAndVerifyMessage) - 434301 ms
  TEST(CryptoServicePackedcTests, signAndVerifyHash) - 438126 ms
  TEST(CryptoServicePackedcTests, exportAndImportKeyPair) - 185486 ms
  TEST(CryptoServicePackedcTests, exportPublicKey) - 138645 ms
  TEST(CryptoServicePackedcTests, purgeKey) - 116330 ms
  TEST(CryptoServicePackedcTests, copyKey) - 5175519 ms
  TEST(CryptoServicePackedcTests, generatePersistentKeys) - 216831 ms
  TEST(CryptoServicePackedcTests, generateVolatileKeys) - 69538 ms
  TEST(CryptoServiceProtobufTests, generateRandomNumbers) - 19120 ms
  TEST(CryptoServiceProtobufTests, asymEncryptDecryptWithSalt) - 1951002 ms
  TEST(CryptoServiceProtobufTests, asymEncryptDecrypt) - 6121119 ms
  TEST(CryptoServiceProtobufTests, signAndVerifyMessage) - 438690 ms
  TEST(CryptoServiceProtobufTests, signAndVerifyHash) - 436268 ms
  TEST(CryptoServiceProtobufTests, exportAndImportKeyPair) - 185425 ms
  TEST(CryptoServiceProtobufTests, exportPublicKey) - 138858 ms
  TEST(CryptoServiceProtobufTests, generatePersistentKeys) - 216731 ms
  TEST(CryptoServiceProtobufTests, generateVolatileKeys) - 69634 ms
  TEST(CryptoServiceLimitTests, volatileRsaKeyPairLimit) - 85415645 ms
  TEST(CryptoServiceLimitTests, volatileEccKeyPairLimit) - 2629875 ms

  OK (46 tests, 46 ran, 798 checks, 0 ignored, 0 filtered out, 122618483 ms)
  ```

#### psa-crypto-api-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-crypto-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Crypto Suite
  ******************************************

  TEST: 201 | DESCRIPTION: Testing crypto key management APIs | UT:  psa_crypto_init
  [Info] Executing tests from non-secure
  [Check 1] Test calling crypto functions before psa_crypto_init
  [Check 2] Test psa_crypto_init
  [Check 3] Test multiple psa_crypto_init 

  TEST RESULT: PASSED

  ******************************************

  TEST: 202 | DESCRIPTION: Testing crypto key management APIs | UT: psa_import_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_import_key 16 bytes AES
  [Check 2] Test psa_import_key 24 bytes AES
  [Check 3] Test psa_import_key 32 bytes AES
  [Check 4] Test psa_import_key 2048 RSA public key
  [Check 5] Test psa_import_key with RSA 2048 keypair
  [Check 6] Test psa_import_key with DES 8 bytes key
  [Check 7] Test psa_import_key with Triple DES 2-Key
  [Check 8] Test psa_import_key with Triple DES 3-Key
  [Check 9] Test psa_import_key with EC Public key
  [Check 10] Test psa_import_key with EC keypair
  [Check 11] Test psa_import_key 16 bytes AES with invalid bits
  [Check 12] Test psa_import_key with key data greater than the algorithm size
  [Check 13] Test psa_import_key with incorrect key data size
  [Check 14] Test psa_import_key with invalid key type value

  TEST RESULT: PASSED

  ******************************************

  TEST: 203 | DESCRIPTION: Testing crypto key management APIs | UT: psa_export_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_export_key 16 Byte AES
  [Check 2] Test psa_export_key 24 Byte AES
  [Check 3] Test psa_export_key 32 Byte AES
  [Check 4] Test psa_export_key 2048 RSA public key
  [Check 5] Test psa_export_key with RSA 2048 keypair
  [Check 6] Test psa_export_key with DES 64 bit key
  [Check 7] Test psa_export_key with Triple DES 2-Key
  [Check 8] Test psa_export_key with Triple DES 3-Key
  [Check 9] Test psa_export_key with EC Public key
  [Check 10] Test psa_export_key with EC keypair
  [Check 11] Test psa_export_key with key policy verify
  [Check 12] Test psa_export_key with less buffer size

  TEST RESULT: PASSED

  ******************************************

  TEST: 204 | DESCRIPTION: Testing crypto key management APIs | UT: psa_export_public_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_export_public_key 16 Byte AES
  [Check 2] Test psa_export_public_key 24 Byte AES
  [Check 3] Test psa_export_public_key 32 Byte AES
  [Check 4] Test psa_export_public_key 2048 RSA public key
  [Check 5] Test psa_export_public_key with RSA 2048 keypair
  [Check 6] Test psa_export_public_key with DES 64 bit key
  [Check 7] Test psa_export_public_key with Triple DES 2-Key
  [Check 8] Test psa_export_public_key with Triple DES 3-Key
  [Check 9] Test psa_export_public_key with EC Public key
  [Check 10] Test psa_export_public_key with EC keypair
  [Check 11] Test psa_export_public_key with less buffer size

  TEST RESULT: PASSED

  ******************************************

  TEST: 205 | DESCRIPTION: Testing crypto key management APIs | UT: psa_destroy_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_destroy_key 16 Byte AES
  [Check 2] Test psa_destroy_key 24 Byte AES
  [Check 3] Test psa_destroy_key 32 Byte AES
  [Check 4] Test psa_destroy_key 2048 RSA public key
  [Check 5] Test psa_destroy_key with RSA 2048 keypair
  [Check 6] Test psa_destroy_key with DES 64 bit key
  [Check 7] Test psa_destroy_key with Triple DES 2-Key
  [Check 8] Test psa_destroy_key with Triple DES 3-Key
  [Check 9] Test psa_destroy_key with EC Public key
  [Check 10] Test psa_destroy_key with EC keypair

  TEST RESULT: PASSED

  ******************************************

  TEST: 206 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_compute
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_compute with MD5 algorithm
  [Check 2] Test psa_hash_compute with RIPEMD160 algorithm
  [Check 3] Test psa_hash_compute with SHA1 algorithm
  [Check 4] Test psa_hash_compute with SHA224 algorithm
  [Check 5] Test psa_hash_compute with SHA256 algorithm
  [Check 6] Test psa_hash_compute with SHA384 algorithm
  [Check 7] Test psa_hash_compute with SHA512 algorithm
  [Check 8] Test psa_hash_compute with small buffer size
  [Check 9] Test psa_hash_compute with invalid algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 207 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_compare
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_compare with MD5 algorithm
  [Check 2] Test psa_hash_compare with RIPEMD160 algorithm
  [Check 3] Test psa_hash_compare with SHA1 algorithm
  [Check 4] Test psa_hash_compare with SHA224 algorithm
  [Check 5] Test psa_hash_compare with SHA256 algorithm
  [Check 6] Test psa_hash_compare with SHA384 algorithm
  [Check 7] Test psa_hash_compare with SHA512 algorithm
  [Check 8] Test psa_hash_compare with incorrect hash
  [Check 9] Test psa_hash_compare with incorrect hash length
  [Check 10] Test psa_hash_compare with invalid algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 208 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_setup - ECDH + HKDF-SHA-256
  [Check 2] Test psa_key_derivation_setup - ECDH, unknown KDF
  [Check 3] Test psa_key_derivation_setup - bad key derivation algorithm
  [Check 4] Test psa_key_derivation_setup - Invalid Algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 209 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_input_bytes
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_input_bytes - Step as Info
  [Check 2] Test psa_key_derivation_input_bytes - Step as secret
  [Check 3] Test psa_key_derivation_input_bytes - Step as salt
  [Check 4] Test psa_key_derivation_input_bytes - Step as label
  [Check 5] Test psa_key_derivation_input_bytes - Step as seed
  [Check 6] Test psa_key_derivation_input_bytes - Invalid step

  TEST RESULT: PASSED

  ******************************************

  TEST: 210 | DESCRIPTION: Testing crypto key attributes APIs | UT: psa_key_attributes_set_get
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_attributes_set_get key attributes

  TEST RESULT: PASSED

  ******************************************

  TEST: 211 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_setup with MD5 algorithm
  [Check 2] Test psa_hash_setup with RIPEMD160 algorithm
  [Check 3] Test psa_hash_setup with SHA1 algorithm
  [Check 4] Test psa_hash_setup with SHA224 algorithm
  [Check 5] Test psa_hash_setup with SHA256 algorithm
  [Check 6] Test psa_hash_setup with SHA384 algorithm
  [Check 7] Test psa_hash_setup with SHA512 algorithm
  [Check 8] Test psa_hash_setup with Invalid hash algorithm
  [Check 9] Test psa_hash_setup with Invalid algorithm
  [Check 10] Test psa_hash_setup with CTR algorithm

  TEST RESULT: PASSED

  ******************************************

  TEST: 212 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_update with MD5 algorithm
  [Check 2] Test psa_hash_update with RIPEMD160 algorithm
  [Check 3] Test psa_hash_update with SHA1 algorithm
  [Check 4] Test psa_hash_update with SHA224 algorithm
  [Check 5] Test psa_hash_update with SHA256 algorithm
  [Check 6] Test psa_hash_update with SHA384 algorithm
  [Check 7] Test psa_hash_update with SHA512 algorithm
  [Check 8] Test psa_hash_update without hash setup
  [Check 9] Test psa_hash_update with completed opertaion handle 

  TEST RESULT: PASSED

  ******************************************

  TEST: 213 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_verify
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_verify with MD5 algorithm
  [Check 2] Test psa_hash_verify with RIPEMD160 algorithm
  [Check 3] Test psa_hash_verify with SHA1 algorithm
  [Check 4] Test psa_hash_verify with SHA224 algorithm
  [Check 5] Test psa_hash_verify with SHA256 algorithm
  [Check 6] Test psa_hash_verify with SHA384 algorithm
  [Check 7] Test psa_hash_verify with SHA512 algorithm
  [Check 8] Test psa_hash_verify with incorrect expected hash
  [Check 9] Test psa_hash_verify with incorrect hash length
  [Check 10] test psa_hash_verify with inactive & invalid operation handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 214 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_finish with MD5 algorithm
  [Check 2] Test psa_hash_finish with RIPEMD160 algorithm
  [Check 3] Test psa_hash_finish with SHA1 algorithm
  [Check 4] Test psa_hash_finish with SHA224 algorithm
  [Check 5] Test psa_hash_finish with SHA256 algorithm
  [Check 6] Test psa_hash_finish with SHA384 algorithm
  [Check 7] Test psa_hash_finish with SHA512 algorithm
  [Check 8] Test psa_hash_finish with invalid hash buffer size
  [Check 9] test psa_hash_finish with inactive operation handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 215 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_abort with MD5 algorithm
  [Check 2] Test psa_hash_abort with RIPEMD160 algorithm
  [Check 3] Test psa_hash_abort with SHA1 algorithm
  [Check 4] Test psa_hash_abort with SHA224 algorithm
  [Check 5] Test psa_hash_abort with SHA256 algorithm
  [Check 6] Test psa_hash_abort with SHA384 algorithm
  [Check 7] Test psa_hash_abort with SHA512 algorithm
  [Check 8] Test psa_hash_finish after calling psa_hash_abort

  TEST RESULT: PASSED

  ******************************************

  TEST: 216 | DESCRIPTION: Testing crypto generator functions APIs | UT: psa_generate_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_generate_key 16 Byte AES
  [Check 2] Test psa_generate_key 24 Byte AES
  [Check 3] Test psa_generate_key 32 Byte AES
  [Check 4] Test psa_generate_key with DES 64 bit key
  [Check 5] Test psa_generate_key with Triple DES 2-Key
  [Check 6] Test psa_generate_key with Triple DES 3-Key
  [Check 7] Test psa_generate_key with RSA 2048 Keypair
  [Check 8] Test psa_generate_key with ECC KeyPair
  [Check 9] Test psa_generate_key with RSA 2048 Public key
  [Check 10] Test psa_generate_key with invalid key type
  [Check 11] Test psa_generate_key with invalid usage flags

  TEST RESULT: PASSED

  ******************************************

  TEST: 217 | DESCRIPTION: Testing crypto generation APIs | UT: psa_generate_random
  [Info] Executing tests from non-secure
  [Check 1] Test psa_generate_random to get 0 Byte data
  [Check 2] Test psa_generate_random to get 16 Byte data
  [Check 3] Test psa_generate_random to get 24 Byte data
  [Check 4] Test psa_generate_random to get 32 Byte data
  [Check 5] Test psa_generate_random to get 64 Byte data
  [Check 6] Test psa_generate_random to get 128 Byte data
  [Check 7] Test psa_generate_random to get 256 Byte data
  [Check 8] Test psa_generate_random to get 512 Byte data
  [Check 9] Test psa_generate_random to get 1000 Byte data

  TEST RESULT: PASSED

  ******************************************

  TEST: 218 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_input_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_input_key 16 Byte Key
  [Check 2] Test psa_key_derivation_input_key with invalid usage
  [Check 3] Test psa_key_derivation_input_key with step as label
  [Check 4] Test psa_key_derivation_input_key with step as info
  [Check 5] Test psa_key_derivation_input_key with step as seed
  [Check 6] Test psa_key_derivation_input_key with step as salt
  [Check 7] Test psa_key_derivation_input_key with key type as AES(not derive)
  [Check 8] Test psa_key_derivation_input_key incorrect key algorithm
  [Check 9] Test psa_key_derivation_input_key with key type as 2048 RSA public key
  [Check 10] Test psa_key_derivation_input_key with key type as RSA 2048 keypair
  [Check 11] Test psa_key_derivation_input_key with zero as step
  [Check 12] Test psa_cipher_decrypt_setup - Invalid key handle
  [Check 13] Test psa_cipher_decrypt_setup - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 219 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_key_agreement
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_key_agreement - ECDH SECP256R1
  [Check 2] Test psa_key_derivation_key_agreement - Invalid step
  [Check 3] Test psa_key_derivation_key_agreement - ECDH SECP384R1
  [Check 4] Test psa_key_derivation_key_agreement - Invalid usage
  [Check 5] Test psa_key_derivation_key_agreement - KDF not a key agreement alg
  [Check 6] Test psa_key_derivation_key_agreement - Public key of different curve
  [Check 7] Test psa_key_derivation_key_agreement - Pub key instead of Prv key
  [Check 8] Test psa_key_derivation_key_agreement - Invalid handle
  [Check 9] Test psa_key_derivation_key_agreement - Zero as handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 220 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_output_bytes
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_output_bytes - HKDF
  [Check 2] Test psa_key_derivation_output_bytes - optional salt
  [Check 3] Test psa_key_derivation_output_bytes - capacity < output_length
  [Check 4] Test psa_key_derivation_output_bytes - missing info
  [Check 5] Test psa_key_derivation_output_bytes - missing salt/secret/info
  [Check 6] Test psa_key_derivation_output_bytes - TLS12_PRF
  [Check 7] Test psa_key_derivation_output_bytes - capacity < output_length
  [Check 8] Test psa_key_derivation_output_bytes - missing seed/secret/label

  TEST RESULT: PASSED

  ******************************************

  TEST: 221 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_output_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_output_key - Key
  [Check 2] Test psa_key_derivation_output_key - Info
  [Check 3] Test psa_key_derivation_output_key - Salt
  [Check 4] Test psa_key_derivation_output_key - Greater Capacity than available
  [Check 5] Test psa_key_derivation_output_key - ECC Public key
  [Check 6] Test psa_key_derivation_output_key -  ECC keypair (wrong key length)
  [Check 7] Test psa_key_derivation_output_key -  RSA Public Key[Check 8] Test psa_key_derivation_output_key -  RSA keypair
  [Check 9] Test psa_key_derivation_output_key - Invalid key size

  TEST RESULT: PASSED

  ******************************************

  TEST: 222 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_abort

  TEST RESULT: PASSED

  ******************************************

  TEST: 223 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_key_derivation_set_get_capacity
  [Info] Executing tests from non-secure
  [Check 1] Test psa_key_derivation_set_get_capacity - < operation's capacity
  [Check 2] Test psa_key_derivation_set_get_capacity - = operation's capacity
  [Check 3] Test psa_key_derivation_set_get_capacity - > operation's capacity
  [Check 4] Test psa_key_derivation_set_get_capacity - unchanged capacity

  TEST RESULT: PASSED

  ******************************************

  TEST: 224 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_encrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_encrypt - CCM - AES - 13B nonce & 8B add data
  [Check 2] Test psa_aead_encrypt - CCM - AES - 13B nonce & 32B add data
  [Check 3] Test psa_aead_encrypt - CCM - AES - 24 bytes Tag length = 4
  [Check 4] Test psa_aead_encrypt - CCM - AES - Zero additional data
  [Check 5] Test psa_aead_encrypt - CCM - AES - Zero plaintext
  [Check 6] Test psa_aead_encrypt - GCM - AES - 12B nonce & 12B add data
  [Check 7] Test psa_aead_encrypt - Unsupported algorithm
  [Check 8] Test psa_aead_encrypt - Invalid usage flag
  [Check 9] Test psa_aead_encrypt - Invalid ciphertext_size
  [Check 10] Test psa_aead_encrypt - Invalid nonce
  [Check 11] Test psa_aead_encrypt - Invalid tag length 0

  TEST RESULT: PASSED

  ******************************************

  TEST: 225 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_decrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_decrypt - CCM - AES - 13B nonce & 8B add data
  [Check 2] Test psa_aead_decrypt - CCM - AES - 13B nonce & 32B add data
  [Check 3] Test psa_aead_decrypt - CCM - AES - 24 bytes Tag length = 4
  [Check 4] Test psa_aead_decrypt - CCM - AES - Zero additional data
  [Check 5] Test psa_aead_decrypt - CCM - AES - Zero plaintext
  [Check 6] Test psa_aead_decrypt - GCM - AES - 12B nonce & 12B add data
  [Check 7] Test psa_aead_decrypt - Unsupported algorithm
  [Check 8] Test psa_aead_decrypt - Invalid usage flag
  [Check 9] Test psa_aead_decrypt - Invalid plaintext_size
  [Check 10] Test psa_aead_decrypt - Invalid nonce
  [Check 11] Test psa_aead_decrypt - Invalid cihpertext
  [Check 12] Test psa_aead_decrypt - Invalid cihpertext_size
  [Check 13] Test psa_aead_decrypt - Invalid tag length 0

  TEST RESULT: PASSED

  ******************************************

  TEST: 226 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_sign_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_sign_setup - HMAC - SHA256
  [Check 2] Test psa_mac_sign_setup - CMAC - AES
  [Check 3] Test psa_mac_sign_setup - Incompatible HMAC for CMAC
  [Check 4] Test psa_mac_sign_setup - Invalid usage flag
  [Check 5] Test psa_mac_sign_setup - Invalid key type
  [Check 6] Test psa_mac_sign_setup - Truncated MAC too large
  [Check 7] Test psa_mac_sign_setup - Truncated MAC too small
  [Check 8] Test psa_mac_sign_setup - Unknown MAC algorithm
  [Check 9] Test psa_mac_sign_setup - Bad algorithm (not a MAC algorithm)
  [Check 10] Test psa_mac_sign_setup invalid key handle
  [Check 11] Test psa_mac_sign_setup zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 227 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_update - HMAC - SHA256 - 64 Byte
  [Check 2] Test psa_mac_update - CMAC - AES - 16 Byte
  [Check 3] Test psa_mac_update - HMAC - SHA512 - 32 Byte
  [Check 4] Test psa_mac_update - HMAC - SHA512 - Invalid operation state

  TEST RESULT: PASSED

  ******************************************

  TEST: 228 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_sign_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_sign_finish  - HMAC - SHA224
  [Check 2] Test psa_mac_sign_finish  - HMAC - SHA256
  [Check 3] Test psa_mac_sign_finish  - HMAC - SHA512
  [Check 4] Test psa_mac_sign_finish  - HMAC - SHA224 - Truncated 8 Byte
  [Check 5] Test psa_mac_sign_finish  - HMAC - SHA224 - Small output buffer
  [Check 6] Test psa_mac_sign_finish  - HMAC - SHA224 - Invalid operation state
  [Check 7] Test psa_mac_sign_finish  - CMAC - AES

  TEST RESULT: PASSED

  ******************************************

  TEST: 229 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_verify_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_verify_setup - HMAC - SHA256
  [Check 2] Test psa_mac_verify_setup - CMAC - AES
  [Check 3] Test psa_mac_verify_setup - Incompatible HMAC for CMAC
  [Check 4] Test psa_mac_verify_setup - Invalid usage flag
  [Check 5] Test psa_mac_verify_setup - Invalid key type
  [Check 6] Test psa_mac_verify_setup - Truncated MAC too large
  [Check 7] Test psa_mac_verify_setup - Truncated MAC too small
  [Check 8] Test psa_mac_verify_setup - Unknown MAC algorithm
  [Check 9] Test psa_mac_verify_setup - Bad algorithm (not a MAC algorithm)
  [Check 10] Test psa_mac_verify_setup invalid key handle
  [Check 11] Test psa_mac_verify_setup zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 230 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_verify_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_verify_finish - HMAC - SHA224
  [Check 2] Test psa_mac_verify_finish - HMAC - SHA256
  [Check 3] Test psa_mac_verify_finish - HMAC - SHA512
  [Check 4] Test psa_mac_verify_finish - HMAC - SHA224 - Truncated 8 Byte
  [Check 5] Test psa_mac_verify_finish - HMAC - SHA224 - Invalid mac length
  [Check 6] Test psa_mac_verify_finish - HMAC - SHA224 - Invalid expected mac
  [Check 7] Test psa_mac_verify_finish - HMAC - SHA224 - Invalid operation state
  [Check 8] Test psa_mac_verify_finish - CMAC - AES

  TEST RESULT: PASSED

  ******************************************

  TEST: 231 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_abort - HMAC - SHA224
  [Check 2] Test psa_mac_abort - HMAC - SHA224 - Truncated 8 Byte
  [Check 3] Test psa_mac_abort - HMAC - SHA256
  [Check 4] Test psa_mac_abort - HMAC - SHA512
  [Check 5] Test psa_mac_abort - CMAC - AES
  [Check 6] Test psa_mac_sign_finish after calling psa_mac_abort

  TEST RESULT: PASSED

  ******************************************

  TEST: 232 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_encrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_encrypt_setup 16 Byte AES
  [Check 2] Test psa_cipher_encrypt_setup 24 Byte AES
  [Check 3] Test psa_cipher_encrypt_setup 32 Byte AES
  [Check 4] Test psa_cipher_encrypt_setup DES 64 bit key
  [Check 5] Test psa_cipher_encrypt_setup Triple DES 2-Key
  [Check 6] Test psa_cipher_encrypt_setup Triple DES 3-Key
  [Check 7] Test psa_cipher_encrypt_setup 16 Byte raw data
  [Check 8] Test psa_cipher_encrypt_setup - not a cipher algorithm
  [Check 9] Test psa_cipher_encrypt_setup - unknown cipher algorithm
  [Check 10] Test psa_cipher_encrypt_setup - incompatible key ARC4
  [Check 11] Test psa_cipher_encrypt_setup - incorrect usage
  [Check 12] Test psa_cipher_encrypt_setup - RSA public key
  [Check 13] Test psa_cipher_encrypt_setup - RSA keypair
  [Check 14] Test psa_cipher_encrypt_setup - EC Public key
  [Check 15] Test psa_cipher_encrypt_setup - EC keypair
  [Check 16] Test psa_cipher_encrypt_setup - Invalid key handle
  [Check 17] Test psa_cipher_encrypt_setup - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 233 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_decrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_decrypt_setup 16 Byte AES
  [Check 2] Test psa_cipher_decrypt_setup 24 Byte AES
  [Check 3] Test psa_cipher_decrypt_setup 32 Byte AES
  [Check 4] Test psa_cipher_decrypt_setup DES 64 bit key
  [Check 5] Test psa_cipher_decrypt_setup Triple DES 2-Key
  [Check 6] Test psa_cipher_decrypt_setup Triple DES 3-Key
  [Check 7] Test psa_cipher_decrypt_setup 16 Byte raw data
  [Check 8] Test psa_cipher_decrypt_setup - not a cipher algorithm
  [Check 9] Test psa_cipher_decrypt_setup - unknown cipher algorithm
  [Check 10] Test psa_cipher_decrypt_setup - incompatible key ARC4
  [Check 11] Test psa_cipher_decrypt_setup - incorrect usage
  [Check 12] Test psa_cipher_decrypt_setup - RSA public key
  [Check 13] Test psa_cipher_decrypt_setup - RSA keypair
  [Check 14] Test psa_cipher_decrypt_setup - EC Public key
  [Check 15] Test psa_cipher_decrypt_setup - EC keypair
  [Check 16] Test psa_cipher_decrypt_setup - Invalid key handle
  [Check 17] Test psa_cipher_decrypt_setup - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 234 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_generate_iv
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_generate_iv 16 Byte AES
  [Check 2] Test psa_cipher_generate_iv 24 Byte AES
  [Check 3] Test psa_cipher_generate_iv 32 Byte AES
  [Check 4] Test psa_cipher_generate_iv DES 64 bit key
  [Check 5] Test psa_cipher_generate_iv DES 2-Key
  [Check 6] Test psa_cipher_generate_iv DES 3-Key
  [Check 7] Test psa_cipher_generate_iv AES - small iv buffer
  [Check 8] Test psa_cipher_generate_iv DES - small iv buffer

  TEST RESULT: PASSED

  ******************************************

  TEST: 235 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_set_iv
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_set_iv 16 Byte AES
  [Check 2] Test psa_cipher_set_iv 24 Byte AES
  [Check 3] Test psa_cipher_set_iv 32 Byte AES
  [Check 4] Test psa_cipher_set_iv DES 64 bit key
  [Check 5] Test psa_cipher_set_iv DES 2-Key
  [Check 6] Test psa_cipher_set_iv DES 3-Key
  [Check 7] Test psa_cipher_set_iv AES - small iv buffer
  [Check 8] Test psa_cipher_set_iv DES - small iv buffer
  [Check 9] Test psa_cipher_set_iv AES - large iv buffer
  [Check 10] Test psa_cipher_set_iv DES - large iv buffer

  TEST RESULT: PASSED

  ******************************************

  TEST: 236 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_update - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_update - Encrypt - AES CBC_NO_PADDING (Short in)
  [Check 3] Test psa_cipher_update - Encrypt - AES CBC_PKCS7
  [Check 4] Test psa_cipher_update - Encrypt - AES CBC_PKCS7 (Short input)
  [Check 5] Test psa_cipher_update - Encrypt - AES CTR
  [Check 6] Test psa_cipher_update - Encrypt - DES CBC (nopad)
  [Check 7] Test psa_cipher_update - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 8] Test psa_cipher_update - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 9] Test psa_cipher_update - Encrypt - small output buffer size
  [Check 10] Test psa_cipher_update - Decrypt - AES CBC_NO_PADDING
  [Check 11] Test psa_cipher_update - Decrypt - AES CBC_NO_PADDING (Short in)
  [Check 12] Test psa_cipher_update - Decrypt - AES CBC_PKCS7
  [Check 13] Test psa_cipher_update - Decrypt - AES CBC_PKCS7 (Short input)
  [Check 14] Test psa_cipher_update - Decrypt - AES CTR
  [Check 15] Test psa_cipher_update - Decrypt - DES CBC (nopad)
  [Check 16] Test psa_cipher_update - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 17] Test psa_cipher_update - Decrypt - 3-key 3DE -CBC (nopad)
  [Check 18] Test psa_cipher_update - Decrypt - small output buffer size
  [Check 19] Test psa_cipher_update without cipher setup

  TEST RESULT: PASSED

  ******************************************

  TEST: 237 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_finish - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_finish - Encrypt - AES CBC_NO_PADDING (Short in)
  [Check 3] Test psa_cipher_finish - Encrypt - AES CBC_PKCS7
  [Check 4] Test psa_cipher_finish - Encrypt - AES CBC_PKCS7 (Short input)
  [Check 5] Test psa_cipher_finish - Encrypt - AES CTR
  [Check 6] Test psa_cipher_finish - Encrypt - AES CTR (short input)
  [Check 7] Test psa_cipher_finish - Encrypt - DES CBC (nopad)
  [Check 8] Test psa_cipher_finish - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 9] Test psa_cipher_finish - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 10] Test psa_cipher_finish - Encrypt - small output buffer size
  [Check 11] Test psa_cipher_finish - Decrypt - AES CBC_NO_PADDING
  [Check 12] Test psa_cipher_finish - Decrypt - AES CBC_NO_PADDING (Short in)
  [Check 13] Test psa_cipher_update - Decrypt - AES CBC_PKCS7
  [Check 14] Test psa_cipher_finish - Decrypt - AES CBC_PKCS7 (Short input)
  [Check 15] Test psa_cipher_finish - Decrypt - AES CTR
  [Check 16] Test psa_cipher_finish - Decrypt - AES CTR (short input)
  [Check 17] Test psa_cipher_finish - Decrypt - DES CBC (nopad)
  [Check 18] Test psa_cipher_finish - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 19] Test psa_cipher_finish - Decrypt - 3-key 3DE -CBC (nopad)

  TEST RESULT: PASSED

  ******************************************

  TEST: 238 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_abort - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_abort - Encrypt - AES CBC_PKCS7
  [Check 3] Test psa_cipher_abort - Encrypt - AES CTR
  [Check 4] Test psa_cipher_abort - Encrypt - DES CBC (nopad)
  [Check 5] Test psa_cipher_abort - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 6] Test psa_cipher_abort - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 7] Test psa_cipher_abort - Decrypt - AES CBC_NO_PADDING
  [Check 8] Test psa_cipher_abort - Decrypt - AES CBC_PKCS7
  [Check 9] Test psa_cipher_abort - Decrypt - AES CTR
  [Check 10] Test psa_cipher_abort - Decrypt - DES CBC (nopad)
  [Check 11] Test psa_cipher_abort - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 12] Test psa_cipher_abort - Decrypt - 3-key 3DE -CBC (nopad)
  [Check 13] Test psa_cipher_update after psa_cipher_abort should fail

  TEST RESULT: PASSED

  ******************************************

  TEST: 239 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_asymmetric_encrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_asymmetric_encrypt - RSA PKCS1V15
  [Check 2] Test psa_asymmetric_encrypt - RSA KEY_PAIR PKCS1V15
  [Check 3] Test psa_asymmetric_encrypt - RSA OAEP SHA256
  [Check 4] Test psa_asymmetric_encrypt - RSA OAEP SHA256 with label
  [Check 5] Test psa_asymmetric_encrypt - RSA KEY_PAIR OAEP SHA256
  [Check 6] Test psa_asymmetric_encrypt - RSA KEY_PAIR OAEP SHA256 with label
  [Check 7] Test psa_asymmetric_encrypt - Small output buffer
  [Check 8] Test psa_asymmetric_encrypt - Invalid algorithm
  [Check 9] Test psa_asymmetric_encrypt - Invalid key type
  [Check 10] Test psa_asymmetric_encrypt - Invalid usage
  [Check 11] Test psa_asymmetric_encrypt - RSA PKCS1V15 - Salt
  [Check 12] Test psa_asymmetric_encrypt - ECC public key
  [Check 13] Test psa_asymmetric_encrypt - Invalid key handle
  [Check 14] Test psa_asymmetric_encrypt - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 240 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_asymmetric_decrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_asymmetric_decrypt - RSA KEY_PAIR PKCS1V15
  [Check 2] Test psa_asymmetric_decrypt - RSA KEY_PAIR OAEP SHA256
  [Check 3] Test psa_asymmetric_decrypt - RSA KEY_PAIR OAEP SHA256 with label
  [Check 4] Test psa_asymmetric_decrypt - Invalid key type (RSA public key)
  [Check 5] Test psa_asymmetric_decrypt - Small output buffer
  [Check 6] Test psa_asymmetric_decrypt - Invalid algorithm
  [Check 7] Test psa_asymmetric_decrypt - Invalid key type (AES Key)
  [Check 8] Test psa_asymmetric_decrypt - Invalid usage
  [Check 9] Test psa_asymmetric_decrypt - RSA PKCS1V15 - Salt
  [Check 10] Test psa_asymmetric_decrypt - Invalid key handle
  [Check 11] Test psa_asymmetric_decrypt - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 241 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_sign_hash
  [Info] Executing tests from non-secure
  [Check 1] Test psa_sign_hash - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_sign_hash - RSA KEY_PAIR PKCS1V15 SHA-256
  [Check 3] Test psa_sign_hash - ECDSA SECP256R1 SHA-256
  [Check 4] Test psa_sign_hash - Invalid key type (RSA public key)
  [Check 5] Test psa_sign_hash - Small output buffer
  [Check 6] Test psa_sign_hash - Invalid algorithm
  [Check 7] Test psa_sign_hash - Invalid key type (AES Key)
  [Check 8] Test psa_sign_hash - Invalid usage
  [Check 9] Test psa_sign_hash - Wrong hash size
  [Check 10] Test psa_sign_hash - Invalid key handle
  [Check 11] Test psa_sign_hash - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 242 | DESCRIPTION: Testing crypto asymmetric APIs | UT: psa_verify_hash
  [Info] Executing tests from non-secure
  [Check 1] Test psa_verify_hash - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_verify_hash - RSA KEY_PAIR PKCS1V15 SHA-256
  [Check 3] Test psa_verify_hash - ECDSA KEY_PAIR SECP256R1 SHA-256
  [Check 4] Test psa_verify_hash - EC public key
  [Check 5] Test psa_verify_hash - RSA public key
  [Check 6] Test psa_verify_hash - Small output buffer
  [Check 7] Test psa_verify_hash - Invalid algorithm
  [Check 8] Test psa_verify_hash - Invalid key type (AES Key)
  [Check 9] Test psa_verify_hash - Invalid usage
  [Check 10] Test psa_verify_hash - Wrong hash size
  [Check 11] Test psa_verify_hash - Wrong signature
  [Check 12] Test psa_verify_hash - Wrong signature size
  [Check 13] Test psa_verify_hash - Invalid key handle
  [Check 14] Test psa_verify_hash - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 243 | DESCRIPTION: Testing crypto key derivation APIs | UT: psa_raw_key_agreement
  [Info] Executing tests from non-secure
  [Check 1] Test psa_raw_key_agreement - ECDH SECP256R1
  [Check 2] Test psa_raw_key_agreement - Small buffer size
  [Check 3] Test psa_raw_key_agreement - ECDH SECP384R1
  [Check 4] Test psa_raw_key_agreement - Invalid usage
  [Check 5] Test psa_raw_key_agreement - Unknown KDF
  [Check 6] Test psa_raw_key_agreement - Not a key agreement alg
  [Check 7] Test psa_raw_key_agreement - Public key on different curve
  [Check 8] Test psa_raw_key_agreement - Public key instead of private key
  [Check 9] Test psa_raw_key_agreement - Invalid key handle
  [Check 10] Test psa_raw_key_agreement - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 244 | DESCRIPTION: Testing crypto key management APIs | UT: psa_copy_key
  [Info] Executing tests from non-secure
  [Check 1] Test psa_copy_key - 2048 RSA public key
  [Check 2] Test psa_copy_key - RSA 2048 keypair
  [Check 3] Test psa_copy_key - Incompatible target policy(source and target)
  [Check 4] Test psa_copy_key - source key with no export usage
  [Check 5] Test psa_copy_key - DES 64 bit key
  [Check 6] Test psa_copy_key - Triple DES 2-Key
  [Check 7] Test psa_copy_key - Triple DES 3-Key
  [Check 8] Test psa_copy_key - EC Public key
  [Check 9] Test psa_copy_key - EC keypair

  TEST RESULT: PASSED

  ******************************************

  TEST: 245 | DESCRIPTION: Testing crypto hash functions APIs | UT: psa_hash_clone
  [Info] Executing tests from non-secure
  [Check 1] Test psa_hash_clone - MD5 algorithm
  [Check 2] Test psa_hash_clone - RIPEMD160 algorithm
  [Check 3] Test psa_hash_clone - SHA1 algorithm
  [Check 4] Test psa_hash_clone - SHA224 algorithm
  [Check 5] Test psa_hash_clone - SHA256 algorithm
  [Check 6] Test psa_hash_clone - SHA384 algorithm
  [Check 7] Test psa_hash_clone - SHA512 algorithm
  [Check 8] Test psa_hash_clone - from an inactive source operation
  [Check 9] Test psa_hash_clone - on an active target operation

  TEST RESULT: PASSED

  ******************************************

  TEST: 246 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_compute
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_compute HMAC SHA 224
  [Check 2] Test psa_mac_compute - Incompactible HMAC for CMAC
  [Check 3] Test psa_mac_compute - Invalid usage
  [Check 4] Test psa_mac_compute - truncated MAC too small
  [Check 5] Test psa_mac_compute - truncated MAC too large
  [Check 6] Test psa_mac_compute - bad algorithm (unknown MAC algorithm)
  [Check 7] Test psa_mac_compute HMAC SHA 256
  [Check 8] Test psa_mac_compute HMAC SHA 512
  [Check 9] Test psa_mac_compute HMAC SHA 224 (truncated to 8 Byte)
  [Check 10] Test psa_mac_compute CMAC AES 128
  [Check 11] Test psa_mac_compute small size buffer
  [Check 12] Test psa_mac_compute - Invalid key type

  TEST RESULT: PASSED

  ******************************************

  TEST: 247 | DESCRIPTION: Testing crypto MAC APIs | UT: psa_mac_verify
  [Info] Executing tests from non-secure
  [Check 1] Test psa_mac_verify HMAC SHA 224
  [Check 2] Test psa_mac_verify HMAC SHA 256
  [Check 3] Test psa_mac_verify - Incompactible HMAC for CMAC
  [Check 4] Test psa_mac_verify - Invalid usage
  [Check 5] Test psa_mac_verify - Truncated MAC too large
  [Check 6] Test psa_mac_verify - Truncated MAC too small
  [Check 7] Test psa_mac_verify - bad algorithm (unknown MAC algorithm)
  [Check 8] Test psa_mac_verify HMAC SHA 512
  [Check 9] Test psa_mac_verify HMAC SHA 224 (truncated to 8 Byte)
  [Check 10] Test psa_mac_verify CMAC AES 128
  [Check 11] Test psa_mac_verify - Invalid key type
  [Check 12] Test psa_mac_verify small size buffer
  [Check 13] Test psa_mac_verify incorrect expected MAC

  TEST RESULT: PASSED

  ******************************************

  TEST: 248 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_encrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_encrypt - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_encrypt - Encrypt - AES CBC_NO_PADDING (Short input)
  [Check 3] Test psa_cipher_encrypt - Encrypt - AES CBC_PKCS7
  [Check 4] Test psa_cipher_encrypt - Encrypt - AES CBC_PKCS7 (Short input)
  [Check 5] Test psa_cipher_encrypt - Encrypt - AES CTR
  [Check 6] Test psa_cipher_encrypt - Encrypt - AES CTR (short input)
  [Check 7] Test psa_cipher_encrypt - Encrypt - DES CBC (nopad)
  [Check 8] Test psa_cipher_encrypt - Encrypt - 2-key 3DE -CBC (nopad)
  [Check 9] Test psa_cipher_encrypt - Encrypt - 3-key 3DE -CBC (nopad)
  [Check 10] Test psa_cipher_encrypt - small output buffer size
  [Check 11] Test psa_cipher_encrypt - Decrypt - AES CBC_NO_PADDING

  TEST RESULT: PASSED

  ******************************************

  TEST: 249 | DESCRIPTION: Testing crypto symmetric cipher APIs | UT: psa_cipher_decrypt
  [Info] Executing tests from non-secure
  [Check 1] Test psa_cipher_decrypt - Encrypt - AES CBC_NO_PADDING
  [Check 2] Test psa_cipher_decrypt - Decrypt - AES CBC_NO_PADDING
  [Check 3] Test psa_cipher_decrypt - Decrypt - AES CBC_NO_PADDING (Short input)
  [Check 4] Test psa_cipher_decrypt - Decrypt - AES CBC_NO_PADDING
  [Check 5] Test psa_cipher_decrypt - Decrypt - AES CBC_PKCS7
  [Check 6] Test psa_cipher_decrypt - Decrypt - AES CBC_PKCS7 (Short input)
  [Check 7] Test psa_cipher_decrypt - Decrypt - AES CTR
  [Check 8] Test psa_cipher_decrypt - Decrypt - DES CBC (nopad)
  [Check 9] Test psa_cipher_decrypt - Decrypt - 2-key 3DE -CBC (nopad)
  [Check 10] Test psa_cipher_decrypt - 3-key 3DE -CBC (nopad)

  TEST RESULT: PASSED

  ******************************************

  TEST: 250 | DESCRIPTION: Testing crypto key management APIs | UT: psa_sign_message
  [Info] Executing tests from non-secure
  [Check 1] Test psa_sign_message - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_sign_message - ECDSA SECP256R1 SHA-256
  [Check 3] Test psa_sign_message - Invalid key type (RSA public key)
  [Check 4] Test psa_sign_message - Small output buffer
  [Check 5] Test psa_sign_message - Invalid algorithm
  [Check 6] Test psa_sign_message - Invalid key type (AES Key)
  [Check 7] Test psa_sign_message - Invalid usage
  [Check 8] Test psa_sign_message - Mismatch key type and Algorithm
  [Check 9] Test psa_sign_message - Alg mismatch in key and API call
  [Check 10] Test psa_sign_message - Invalid key handle
  [Check 11] Test psa_sign_message - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 251 | DESCRIPTION: Testing crypto key management APIs | UT: psa_verify_message
  [Info] Executing tests from non-secure
  [Check 1] Test psa_verify_message - RSA KEY_PAIR PKCS1V15 RAW
  [Check 2] Test psa_verify_message - RSA Public Key PKCS1V15 RAW
  [Check 3] Test psa_verify_message - RSA KEY_PAIR PKCS1V15 SHA-256
  [Check 4] Test psa_verify_message - ECDSA KEY_PAIR SECP256R1 SHA-256
  [Check 5] Test psa_verify_message - ECDSA Public Key SECP256R1 SHA-256
  [Check 6] Test psa_verify_message - Small output buffer
  [Check 7] Test psa_verify_message - Invalid algorithm
  [Check 8] Test psa_verify_message - Invalid key type (AES Key)
  [Check 9] Test psa_verify_message - Invalid usage
  [Check 10] Test psa_verify_message - Wrong message size
  [Check 11] Test psa_verify_message - Wrong signature
  [Check 12] Test psa_verify_message - Wrong signature size
  [Check 13] Test psa_verify_message - Invalid key handle
  [Check 14] Test psa_verify_message - Zero as key handle

  TEST RESULT: PASSED

  ******************************************

  TEST: 252 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_encrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_encrypt_setup - CCM - AES
  [Check 2] Test psa_aead_encrypt_setup - CCM - AES - Tag length = 4
  [Check 3] Test psa_aead_encrypt_setup - CCM - AES - Mismatched tag length
  [Check 4] Test psa_aead_encrypt_setup - CCM - AES - Default Tag length
  [Check 5] Test psa_aead_encrypt_setup - GCM - AES
  [Check 6] Test psa_aead_encrypt_setup - CCM - DES Invalid key
  [Check 7] Test psa_aead_encrypt_setup - Invalid usage flag

  TEST RESULT: PASSED

  ******************************************

  TEST: 253 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_decrypt_setup
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_decrypt_setup - CCM - AES
  [Check 2] Test psa_aead_decrypt_setup - CCM - AES - Tag length = 4
  [Check 3] Test psa_aead_decrypt_setup - CCM - AES - Mismatched tag length
  [Check 4] Test psa_aead_decrypt_setup - CCM - AES - Default Tag length
  [Check 5] Test psa_aead_decrypt_setup - GCM - AES
  [Check 6] Test psa_aead_decrypt_setup - CCM - DES Invalid key
  [Check 7] Test psa_aead_decrypt_setup - Invalid usage flag

  TEST RESULT: PASSED

  ******************************************

  TEST: 254 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_generate_nonce
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_generate_nonce - CCM
  [Check 2] Test psa_aead_generate_nonce - CCM - Tag length = 4
  [Check 3] Test psa_aead_generate_nonce - CCM - Small buffer size
  [Check 4] Test psa_aead_generate_nonce - CCM - Uninitialized operation
  [Check 5] Test psa_aead_generate_nonce - CCM - Decrypt operation
  [Check 6] Test psa_aead_generate_nonce - GCM
  [Check 7] Test psa_aead_generate_nonce - GCM - Decrypt operation

  TEST RESULT: PASSED

  ******************************************

  TEST: 255 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_set_nonce
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_set_nonce - Encrypt - CCM
  [Check 2] Test psa_aead_set_nonce - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_set_nonce - Encrypt - CCM - Small nonce size
  [Check 4] Test psa_aead_set_nonce - Encrypt - CCM - Large nonce size
  [Check 5] Test psa_aead_set_nonce - Encrypt - CCM - Invalid operation state
  [Check 6] Test psa_aead_set_nonce - Encrypt - GCM
  [Check 7] Test psa_aead_set_nonce - Decrypt - CCM
  [Check 8] Test psa_aead_set_nonce - Decrypt - CCM - Tag length = 4
  [Check 9] Test psa_aead_set_nonce - Decrypt - CCM - Small nonce size
  [Check 10] Test psa_aead_set_nonce - Decrypt - CCM - Large nonce size
  [Check 11] Test psa_aead_set_nonce - Decrypt - CCM - Invalid operation state
  [Check 12] Test psa_aead_set_nonce - Decrypt - GCM

  TEST RESULT: PASSED

  ******************************************

  TEST: 256 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_set_lengths
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_set_lengths - Encrypt - CCM
  [Check 2] Test psa_aead_set_lengths - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_set_lengths - Encrypt - CCM - Zero ad_length
  [Check 4] Test psa_aead_set_lengths - Encrypt - CCM - Zero plaintext_length
  [Check 5] Test psa_aead_set_lengths - Encrypt - CCM - Invalid operation state
  [Check 6] Test psa_aead_set_lengths - Encrypt - GCM
  [Check 7] Test psa_aead_set_lengths - Decrypt - CCM
  [Check 8] Test psa_aead_set_lengths - Decrypt - CCM - Tag length = 4
  [Check 9] Test psa_aead_set_lengths - Decrypt - CCM - Zero ad_length
  [Check 10] Test psa_aead_set_lengths - Decrypt - CCM - Zero plaintext_length
  [Check 11] Test psa_aead_set_lengths - Decrypt - CCM - Invalid operation state
  [Check 12] Test psa_aead_set_lengths - Decrypt - GCM

  TEST RESULT: PASSED

  ******************************************

  TEST: 257 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_update_ad
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_update_ad - Encrypt - CCM
  [Check 2] Test psa_aead_update_ad - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_update_ad - Encrypt - CCM - Zero ad_length
  [Check 4] Test psa_aead_update_ad - Encrypt - CCM - Zero plaintext_length
  [Check 5] Test psa_aead_update_ad - Encrypt - CCM - Invalid operation state
  [Check 6] Test psa_aead_update_ad - Encrypt - CCM - Overflow input length
  [Check 7] Test psa_aead_update_ad - Decrypt - CCM
  [Check 8] Test psa_aead_update_ad - Decrypt - CCM - Tag length = 4
  [Check 9] Test psa_aead_update_ad - Decrypt - CCM - Zero ad_length
  [Check 10] Test psa_aead_update_ad - Decrypt - CCM - Zero plaintext_length
  [Check 11] Test psa_aead_update_ad - Decrypt - CCM - Invalid operation state
  [Check 12] Test psa_aead_update_ad - Decrypt - CCM - Overflow input length

  TEST RESULT: PASSED

  ******************************************

  TEST: 258 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_update
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_update - Encrypt - CCM
  [Check 2] Test psa_aead_update - Encrypt - CCM - Tag length = 4
  [Check 3] Test psa_aead_update - Encrypt - CCM - Zero ad_length
  [Check 4] Test psa_aead_update - Encrypt - CCM - Zero plaintext_length
  [Check 5] Test psa_aead_update - Encrypt - CCM - Small buffer size
  [Check 6] Test psa_aead_update - Encrypt - CCM - Less add data than specified
  [Check 7] Test psa_aead_update - Encrypt - CCM - Overflow input length
  [Check 8] Test psa_aead_update - Encrypt - CCM - Invalid operation state
  [Check 9] Test psa_aead_update - Decrypt - CCM
  [Check 10] Test psa_aead_update - Decrypt - CCM - Tag length = 4
  [Check 11] Test psa_aead_update - Decrypt - CCM - Zero ad_length
  [Check 12] Test psa_aead_update - Decrypt - CCM - Zero plaintext_length
  [Check 13] Test psa_aead_update - Decrypt - CCM - Small buffer size
  [Check 14] Test psa_aead_update - Decrypt - Less add data than specified
  [Check 15] Test psa_aead_update - Decrypt - CCM - Overflow input length
  [Check 16] Test psa_aead_update - Decrypt - CCM - Invalid operation state

  TEST RESULT: PASSED

  ******************************************

  TEST: 259 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_finish
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_finish - AES-CCM
  [Check 2] Test psa_aead_finish - AES-CCM 24 bytes Tag length = 4
  [Check 3] Test psa_aead_finish - Small buffer size
  [Check 4] Test psa_aead_finish - Input length is less than plaintext length
  [Check 5] Test psa_aead_finish - GCM - 16B AES - 12B Nonce & 12B additional data

  TEST RESULT: PASSED

  ******************************************

  TEST: 260 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_abort
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_abort - Encrypt - CCM - AES
  [Check 2] Test psa_aead_abort - Encrypt - GCM - AES
  [Check 3] Test psa_aead_abort - Decrypt - CCM - AES
  [Check 4] Test psa_aead_abort - Decrypt - GCM - AES
  [Check 5] Test psa_aead_abort with all initializations

  TEST RESULT: PASSED

  ******************************************

  TEST: 261 | DESCRIPTION: Testing crypto AEAD APIs | UT: psa_aead_verify
  [Info] Executing tests from non-secure
  [Check 1] Test psa_aead_verify - AES-CCM
  [Check 2] Test psa_aead_verify - AES-CCM 24 bytes Tag length = 4
  [Check 3] Test psa_aead_verify - Small buffer size
  [Check 4] Test psa_aead_verify - Input length is less than plaintext length
  [Check 5] Test psa_aead_verify - GCM - 16B AES - 12B Nounce & 12B addi data

  TEST RESULT: PASSED

  ******************************************

  ************ Crypto Suite Report **********
  TOTAL TESTS     : 61
  TOTAL PASSED    : 61
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 0
  ******************************************

  Entering standby.. 
  ```

#### psa-its-api-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-its-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Storage Suite
  ******************************************

  TEST: 401 | DESCRIPTION: UID not found check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call get API for UID 6 which is not set
  [Check 2] Call get_info API for UID 6 which is not set
  [Check 3] Call remove API for UID 6 which is not set
  [Check 4] Call get API for UID 6 which is removed
  [Check 5] Call get_info API for UID 6 which is removed
  [Check 6] Call remove API for UID 6 which is removed
  Set storage for UID 6
  [Check 7] Call get API for different UID 5
  [Check 8] Call get_info API for different UID 5
  [Check 9] Call remove API for different UID 5

  TEST RESULT: PASSED

  ******************************************

  TEST: 402 | DESCRIPTION: Write once error check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Update the flag of UID 1 with WRITE_ONCE flag
  [Check 2] Try to remove the UID 1 having WRITE_ONCE flag
  [Check 3] Create a new UID 2 with WRITE_ONCE flag
  [Check 4] Try to remove the UID 2 having WRITE_ONCE flag
  [Check 5] Try to change the length of write_once UID 2
  [Check 6] Check UID removal still fails
  [Check 7] Try to change the WRITE_ONCE flag to None for UID 2
  [Check 8] Check UID removal still fails

  TEST RESULT: PASSED

  ******************************************

  TEST: 403 | DESCRIPTION: Insufficient space check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Overload storage space
  UID 13 set failed due to insufficient space
  Remove all registered UIDs
  [Check 2] Overload storage again to verify all previous UID removed
  UID 13 set failed due to insufficient space
  Remove all registered UIDs

  TEST RESULT: PASSED

  ******************************************

  TEST: 404 | DESCRIPTION: Data Consistency check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call set API with reduced length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with default length - TEST_BUFF_SIZE

  TEST RESULT: PASSED

  ******************************************

  TEST: 405 | DESCRIPTION: Success scenarios check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Set UID with data length zero and call storage APIs
  [Check 2] Resetting the length check

  TEST RESULT: PASSED

  ******************************************

  TEST: 406 | DESCRIPTION: Check for storage create flags | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call set API with flag - PSA_STORAGE_FLAG_NONE
  [Check 2] Call set API with flag - PSA_STORAGE_FLAG_NO_CONFIDENTIALITY
  [Check 3] Call set API with flag - PSA_STORAGE_FLAG_NO_REPLAY_PROTECTION

  TEST RESULT: PASSED

  ******************************************

  TEST: 407 | DESCRIPTION: Incorrect Size check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  Create a valid Storage - TEST_BUFF_SIZE/2
  Increase the length of storage - TEST_BUFF_SIZE
  [Check 1] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with old length - TEST_BUFF_SIZE/4
  Decrease the length of storage - TEST_BUFF_SIZE/4
  [Check 3] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 4] Call get API with old length - TEST_BUFF_SIZE
  [Check 5] Call get API with valid length - TEST_BUFF_SIZE/4

  TEST RESULT: PASSED

  ******************************************

  TEST: 408 | DESCRIPTION: Invalid offset check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Try to access data with varying valid offset
  [Check 2] Try to access data with varying invalid offset

  TEST RESULT: PASSED

  ******************************************

  TEST: 409 | DESCRIPTION: Invalid Arguments check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Call set API with NULL pointer and data length 0
  [Check 2] Call get API with NULL read buffer and data length 0
  [Check 3] Remove the UID
  [Check 4] Call get_info API to verify UID removed
  [Check 5] Create UID with zero data_len and valid write buffer
  [Check 8] Call get API with NULL read buffer and data length 0
  [Check 9] Increase the length

  TEST RESULT: PASSED

  ******************************************

  TEST: 410 | DESCRIPTION: UID value zero check | UT: ITS
  [Info] Executing tests from non-secure

  [Info] Executing ITS tests
  [Check 1] Creating storage with UID 0 should fail
  [Check 2] Get_info for UID 0 should fail
  [Check 3] Removing storage with UID 0 should fail

  TEST RESULT: PASSED

  ******************************************

  ************ Storage Suite Report **********
  TOTAL TESTS     : 10
  TOTAL PASSED    : 10
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 0
  ******************************************

  Entering standby.. 
  ```

#### psa-ps-api-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-ps-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Storage Suite
  ******************************************

  TEST: 401 | DESCRIPTION: UID not found check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call get API for UID 6 which is not set
  [Check 2] Call get_info API for UID 6 which is not set
  [Check 3] Call remove API for UID 6 which is not set
  [Check 4] Call get API for UID 6 which is removed
  [Check 5] Call get_info API for UID 6 which is removed
  [Check 6] Call remove API for UID 6 which is removed
  Set storage for UID 6
  [Check 7] Call get API for different UID 5
  [Check 8] Call get_info API for different UID 5
  [Check 9] Call remove API for different UID 5

  TEST RESULT: PASSED

  ******************************************

  TEST: 402 | DESCRIPTION: Write once error check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Update the flag of UID 1 with WRITE_ONCE flag
  [Check 2] Try to remove the UID 1 having WRITE_ONCE flag
  [Check 3] Create a new UID 2 with WRITE_ONCE flag
  [Check 4] Try to remove the UID 2 having WRITE_ONCE flag
  [Check 5] Try to change the length of write_once UID 2
  [Check 6] Check UID removal still fails
  [Check 7] Try to change the WRITE_ONCE flag to None for UID 2
  [Check 8] Check UID removal still fails

  TEST RESULT: PASSED

  ******************************************

  TEST: 403 | DESCRIPTION: Insufficient space check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Overload storage space
  UID 13 set failed due to insufficient space
  Remove all registered UIDs
  [Check 2] Overload storage again to verify all previous UID removed
  UID 13 set failed due to insufficient space
  Remove all registered UIDs

  TEST RESULT: PASSED

  ******************************************

  TEST: 404 | DESCRIPTION: Data Consistency check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set API with reduced length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with default length - TEST_BUFF_SIZE

  TEST RESULT: PASSED

  ******************************************

  TEST: 405 | DESCRIPTION: Success scenarios check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Set UID with data length zero and call storage APIs
  [Check 2] Resetting the length check

  TEST RESULT: PASSED

  ******************************************

  TEST: 406 | DESCRIPTION: Check for storage create flags | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set API with flag - PSA_STORAGE_FLAG_NONE
  [Check 2] Call set API with flag - PSA_STORAGE_FLAG_NO_CONFIDENTIALITY
  [Check 3] Call set API with flag - PSA_STORAGE_FLAG_NO_REPLAY_PROTECTION

  TEST RESULT: PASSED

  ******************************************

  TEST: 407 | DESCRIPTION: Incorrect Size check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  Create a valid Storage - TEST_BUFF_SIZE/2
  Increase the length of storage - TEST_BUFF_SIZE
  [Check 1] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 2] Call get API with old length - TEST_BUFF_SIZE/4
  Decrease the length of storage - TEST_BUFF_SIZE/4
  [Check 3] Call get API with old length - TEST_BUFF_SIZE/2
  [Check 4] Call get API with old length - TEST_BUFF_SIZE
  [Check 5] Call get API with valid length - TEST_BUFF_SIZE/4

  TEST RESULT: PASSED

  ******************************************

  TEST: 408 | DESCRIPTION: Invalid offset check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Try to access data with varying valid offset
  [Check 2] Try to access data with varying invalid offset

  TEST RESULT: PASSED

  ******************************************

  TEST: 409 | DESCRIPTION: Invalid Arguments check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set API with NULL pointer and data length 0
  [Check 2] Call get API with NULL read buffer and data length 0
  [Check 3] Remove the UID
  [Check 4] Call get_info API to verify UID removed
  [Check 5] Create UID with zero data_len and valid write buffer
  [Check 8] Call get API with NULL read buffer and data length 0
  [Check 9] Increase the length

  TEST RESULT: PASSED

  ******************************************

  TEST: 410 | DESCRIPTION: UID value zero check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Creating storage with UID 0 should fail
  [Check 2] Get_info for UID 0 should fail
  [Check 3] Removing storage with UID 0 should fail

  TEST RESULT: PASSED

  ******************************************

  TEST: 411 | DESCRIPTION: Optional APIs: UID not found check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set_extended API for UID 5 which is not set
  [Check 2] Call create API with length different than original
  [Check 3] Call create API with flag value different than original
  [Check 4] Call create API with parameters different than original
  [Check 5] Call set_extended API for UID 5 which is removed

  TEST RESULT: PASSED

  ******************************************

  TEST: 412 | DESCRIPTION: Optional APIs: Invalid arguments and offset invalid | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call set_extended API with invalid offset + length
  [Check 2] Call set_extended API with invalid offset
  [Check 3] Call set_extended API with offset equals length
  [Check 4] Call set_extended API with invalid offset + length
  [Check 5] Overwrite the whole data with set API
  [Check 6] Call create API with UID 0
  [Check 7] Call set_extended API with UID 0
  [Check 8] Call remove API with UID 0

  TEST RESULT: PASSED

  ******************************************

  TEST: 413 | DESCRIPTION: Set_Extended and Create api : Success | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Create storage using create API for 0 length
  [Check 2] Call set_extended for zero storage length
  [Check 3] Remove the storage
  [Check 4] Valid data written by multiple set_extended
  [Check 5] Overwrite whole data using SET API
  [Check 6] Validate the data using get API
  [Check 7] Call create API for existing UID with same parameters
  [Check 8] Validity of data after create API call
  [Check 9] Remove the UID
  [Check 10] No duplicate entry of UID present

  TEST RESULT: PASSED

  ******************************************

  TEST: 414 | DESCRIPTION: Optional APIs not supported check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests

  TEST RESULT: SKIPPED (Skip Code=0x2b)

  ******************************************

  TEST: 415 | DESCRIPTION: Create API write_once flag value check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  [Check 1] Call create API with write_once flag

  TEST RESULT: PASSED

  ******************************************

  TEST: 416 | DESCRIPTION: Storage assest capacity modification check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  Optional PS APIs are supported.
  [Check 1] Create API call for existing UID
  [Check 2] Call to set API call for existing UID
  [Check 3] Access old capacity using set_extended API
  [Check 4] Creation of new storage assest
  [Check 5] Create API call for existing UID

  TEST RESULT: PASSED

  ******************************************

  TEST: 417 | DESCRIPTION: Storage assest capacity modification check | UT: PS
  [Info] Executing tests from non-secure

  [Info] Executing PS tests
  Optional PS APIs are supported.
  [Check 1] Set data in first half of storage
  [Check 2] Set data having gap with existing data 
  [Check 3] Overwrite and extend existing data
  [Check 4] Check the storage attributes

  TEST RESULT: PASSED

  ******************************************

  ************ Storage Suite Report **********
  TOTAL TESTS     : 17
  TOTAL PASSED    : 16
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 1
  ******************************************

  Entering standby.. 

  #echo 
  ```

#### psa-iat-api-test

  Test passed.

  Test log:
  ```
    LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/psa-iat-api-test

  ***** PSA Architecture Test Suite - Version 1.4 *****

  Running.. Attestation Suite
  ******************************************

  TEST: 601 | DESCRIPTION: Testing attestation initial attestation APIs | UT: psa_initial_attestation
  [Info] Executing tests from non-secure
  [Check 1] Test psa_initial_attestation_get_token with Challenge 32
  [Check 2] Test psa_initial_attestation_get_token with Challenge 48
  [Check 3] Test psa_initial_attestation_get_token with Challenge 64
  [Check 4] Test psa_initial_attestation_get_token with zero challenge size
  [Check 5] Test psa_initial_attestation_get_token with small challenge size
  [Check 6] Test psa_initial_attestation_get_token with invalid challenge size
  [Check 7] Test psa_initial_attestation_get_token with large challenge size
  [  248.643030] arm_tstee arm-ffa-7: invoke_func rpc status: -6
  call():233 failed to invoke command: 22
  [Check 8] Test psa_initial_attestation_get_token with zero as token size
  [Check 9] Test psa_initial_attestation_get_token with small token size
  [Check 10] Test psa_initial_attestation_get_token_size with Challenge 32
  [Check 11] Test psa_initial_attestation_get_token_size with Challenge 48
  [Check 12] Test psa_initial_attestation_get_token_size with Challenge 64
  [Check 13] Test psa_initial_attestation_get_token_size with zero challenge size
  [Check 14] Test psa_initial_attestation_get_token_size with small challenge size
  [Check 15] Test psa_initial_attestation_get_token_size with invalid challenge size
  [Check 16] Test psa_initial_attestation_get_token_size with large challenge size

  TEST RESULT: PASSED

  ******************************************

  ************ Attestation Suite Report **********
  TOTAL TESTS     : 1
  TOTAL PASSED    : 1
  TOTAL SIM ERROR : 0
  TOTAL FAILED    : 0
  TOTAL SKIPPED   : 0
  ******************************************

  Entering standby.. 
  ```

#### ts-demo
  
  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install-btest/arm-linux/bin/ts-demo

  Demonstrates use of trusted services from an application
  ---------------------------------------------------------
  A client requests a set of crypto operations performed by
  the Crypto service.  Key storage for persistent keys is
  provided by the Secure Storage service via the ITS client.

  Generating random bytes length: 1
    Operation successful
    Random bytes: 
      06
  Generating random bytes length: 7
    Operation successful
    Random bytes: 
      7B B1 E7 94 14 B0 7E
  Generating random bytes length: 128
    Operation successful
    Random bytes: 
      0A 51 67 35 0C 1A EB FA
      DF C9 7F D1 1A 1A 9A 24
      11 50 A0 86 57 C5 A9 9C
      5E BE A9 D8 1E 0A 06 4B
      C3 C7 93 73 C5 25 0C 9B
      29 60 53 8B E0 AC 11 56
      FE 7C 72 EF E5 4D 6A D3
      7B 23 A6 9D 62 6D 1E 50
      01 24 CB 6D 3D 4C ED 34
      F7 E9 E2 9A BB E5 66 7D
      F5 C0 3A C0 CC FE C3 B7
      ED FF 9A DC 08 11 2F 4D
      4F 20 AD D5 2F CD 17 1C
      F5 1A DE E9 08 29 E7 2F
      C4 37 62 AD 62 A8 69 E1
      FC 95 DE 4E 1D FE 5F 26
  Generating ECC signing key
    Operation successful
  Signing message: "The quick brown fox" using key: 256
    Operation successful
    Signature bytes: 
      CC 29 A8 23 7E F2 19 84
      52 4E AA 33 1D 85 C7 9C
      59 31 E3 74 C4 39 B2 49
      79 15 EF 28 4C 23 24 E6
      75 78 98 1F 5B 73 6C 23
      3B 1C F6 B7 30 44 DD 00
      7C 77 3C 74 52 BB 7E E8
      06 99 46 F3 53 B8 73 D5
  Verify signature using original message: "The quick brown fox"
    Operation successful
  Verify signature using modified message: "!he quick brown fox"
    Successfully detected modified message
  Signing message: "jumps over the lazy dog" using key: 256
    Operation successful
    Signature bytes: 
      C3 02 6E 28 FF 03 EC 25
      12 F8 CB 04 C0 AC 7C E8
      3A BC DA 04 FE 46 FC 14
      5A 57 E1 DE BC 32 E4 F2
      EF 53 7F 23 10 24 65 2A
      78 AE 57 F4 3D 35 0E 69
      C5 8D 5D 01 31 E7 6E 7E
      02 8D A3 CC 33 6A B5 31
  Verify signature using original message: "jumps over the lazy dog"
    Operation successful
  Verify signature using modified message: "!umps over the lazy dog"
    Successfully detected modified message
  Generating RSA encryption key
    Operation successful
  Encrypt message: "Top secret" using RSA key: 257
    Operation successful
    Encrypted message: 
      58 E4 BA F9 16 BF 4B 7D
      F2 8D 25 F3 A8 62 E8 BF
      B4 53 89 A9 4F 0E 54 FC
      FB C1 18 02 9E DC F2 A7
      CE 17 04 A7 AD 70 40 75
      82 5B EF F0 AD 2D 07 1F
      66 CF 02 C1 5D EB 08 5B
      40 92 93 E8 08 14 B6 43
      FC 38 D7 83 42 2A EF 34
      96 32 D9 DC 9E 2A D5 CF
      FE 19 29 A9 A3 85 D8 24
      58 5A BB EF 9A DC 8F 2F
      D3 18 11 88 CC 89 10 5A
      98 82 81 03 CD 91 CA 29
      8E E2 61 81 CF B9 B5 CA
      DA 79 E1 41 B1 68 2D 47
  Decrypting message using RSA key: 257
    Operation successful
    Decrypted message: "Top secret"
  Exporting public key: 256
    Operation successful
    Public key bytes: 
      04 4D 10 A7 E2 1C 08 63
      46 F6 60 CE A2 FE 42 08
      B1 96 E4 C4 C7 E9 79 0D
      19 7C 54 AB F5 AC F2 A4
      24 63 B3 C7 64 9E C8 52
      69 46 05 07 0B 93 07 86
      B6 B4 D4 F0 29 C9 75 A9
      55 7A E3 AB 47 BD BF E1
      E5
  Destroying signing key: 256
    Operation successful
  Destroying encryption key: 257
    Operation successful

  *** ts-demo was successful ***
  ```

## smmgw

Verify the SmmGW SP (UEFI Variable Services)

Build an end-to-end integration using `optee/build` and execute relevant tests on the target platform.

Notes:
  * UEFI variable authentication is enabled.

make flags:
  ```
  MEASURED_BOOT=n \
  SPMC_TESTS=n \
  TS_SMM_GATEWAY=y \
  TS_UEFI_TESTS=y \
  DEFAULT_SP_CONFIG=default-sp \
  SP_PACKAGING_METHOD=fip
  ```

SP deployment configuration:

  | sp-name | binary format | packaging | notes |
  |---------|---------------|-----------|-------|
  | psa-its | raw-binary           | fip  | Uses the RAM buffer storage backend.      |
  | psa-ps  | raw-binary           | fip  | Uses the RAM buffer storage backend.     |
  | psa-crypto | raw-binary           | fip  |       |
  | logging | raw-binary           | fip  |       |
  | blk | raw-binary           | fip  | Not connected to other SPs.      |
  | smmgw | raw-binary           | fip  |       |

### Tests

#### ts-service-test

  Test passed.

  Test log:
  ```
  export LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib; /mnt/host/out/ts-install/arm-linux/bin/ts-service-test -v $(/mnt/host/out/ts-install/arm-linux/bin/ts-service-test -lg | sed 's/Attestation[^ ]*//g;s/Fwu[^ ]*//g; s/  */ -sg /g;') 
  
  TEST(PsServiceTests, createAndSetExtended) - 24009 ms
  TEST(PsServiceTests, createAndSet) - 9744 ms
  TEST(PsServiceTests, storeNewItem) - 10006 ms
  TEST(ItsServiceTests, storeNewItem) - 8396 ms
  TEST(CryptoKeyDerivationServicePackedcTests, deriveAbort) - 10062 ms
  TEST(CryptoKeyDerivationServicePackedcTests, hkdfDeriveBytes) - 10019 ms
  TEST(CryptoKeyDerivationServicePackedcTests, hkdfDeriveKey) - 10124 ms
  TEST(CryptoMacServicePackedcTests, macAbort) - 8464 ms
  TEST(CryptoMacServicePackedcTests, signAndVerify) - 54600 ms
  TEST(CryptoCipherServicePackedcTests, cipherAbort) - 8360 ms
  TEST(CryptoCipherServicePackedcTests, encryptDecryptRoundtrip) - 32887 ms
  TEST(CryptoHashServicePackedcTests, hashAbort) - 9773 ms
  TEST(CryptoHashServicePackedcTests, hashAndVerify) - 13955 ms
  TEST(CryptoHashServicePackedcTests, calculateHash) - 7205 ms
  TEST(CryptoServicePackedcTests, getUefiPrivAuthVarFingerprint) - 7828 ms
  TEST(CryptoServicePackedcTests, verifyPkcs7Signature) - 142642 ms
  TEST(CryptoServicePackedcTests, generateRandomNumbers) - 18171 ms
  TEST(CryptoServicePackedcTests, asymEncryptDecryptWithSalt) - 1150532 ms
  TEST(CryptoServicePackedcTests, asymEncryptDecrypt) - 4552938 ms
  TEST(CryptoServicePackedcTests, signAndVerifyEat) - 366801 ms
  TEST(CryptoServicePackedcTests, signAndVerifyMessage) - 370383 ms
  TEST(CryptoServicePackedcTests, signAndVerifyHash) - 373622 ms
  TEST(CryptoServicePackedcTests, exportAndImportKeyPair) - 48264 ms
  TEST(CryptoServicePackedcTests, exportPublicKey) - 73104 ms
  TEST(CryptoServicePackedcTests, purgeKey) - 44347 ms
  TEST(CryptoServicePackedcTests, copyKey) - 1759851 ms
  TEST(CryptoServicePackedcTests, generatePersistentKeys) - 79270 ms
  TEST(CryptoServicePackedcTests, generateVolatileKeys) - 69934 ms
  TEST(CryptoServiceProtobufTests, generateRandomNumbers) - 18901 ms
  TEST(CryptoServiceProtobufTests, asymEncryptDecryptWithSalt) - 1463101 ms
  TEST(CryptoServiceProtobufTests, asymEncryptDecrypt) - 1693462 ms
  TEST(CryptoServiceProtobufTests, signAndVerifyMessage) - 372356 ms
  TEST(CryptoServiceProtobufTests, signAndVerifyHash) - 369469 ms
  TEST(CryptoServiceProtobufTests, exportAndImportKeyPair) - 48171 ms
  TEST(CryptoServiceProtobufTests, exportPublicKey) - 73483 ms
  TEST(CryptoServiceProtobufTests, generatePersistentKeys) - 79659 ms
  TEST(CryptoServiceProtobufTests, generateVolatileKeys) - 69311 ms
  TEST(CryptoServiceLimitTests, volatileRsaKeyPairLimit) - 87492568 ms
  TEST(CryptoServiceLimitTests, volatileEccKeyPairLimit) - 2621511 ms

  OK (46 tests, 39 ran, 356 checks, 0 ignored, 7 filtered out, 103592231 ms)
  ```

#### uefi-test

  Test passed.

  Test log:
  ```
  LD_LIBRARY_PATH=/mnt/host/ts_dep_bin/ts-install/arm-linux/lib /mnt/host/out/ts-install/arm-linux/bin/uefi-test -v

  TEST(SmmVariableAttackTests, getCheckPropertyWithMaxSizeName) - 3109 ms
  TEST(SmmVariableAttackTests, getCheckPropertyWithOversizeName) - 1289 ms
  TEST(SmmVariableAttackTests, setCheckPropertyWithMaxSizeName) - 1268 ms
  TEST(SmmVariableAttackTests, setCheckPropertyWithOversizeName) - 1269 ms
  TEST(SmmVariableAttackTests, enumerateWithSizeMaxNameSize) - 9274 ms
  TEST(SmmVariableAttackTests, setAndGetWithSizeMaxNameSize) - 2660 ms
  TEST(SmmVariableAttackTests, setAndGetWithOversizeName) - 2465 ms
  TEST(SmmVariableAttackTests, setWithSizeMaxNameSize) - 1296 ms
  TEST(SmmVariableAttackTests, setWithOversizeName) - 1432 ms
  TEST(SmmVariableAttackTests, setWithSizeMaxDataSize) - 1354 ms
  TEST(SmmVariableAttackTests, setWithOversizeData) - 1275 ms
  TEST(SmmVariableServiceTests, bootVarAuthenticationSignatureVerifyFailure) - 530477 ms
  TEST(SmmVariableServiceTests, bootVarAuthenticationChangePK) - 180939 ms
  TEST(SmmVariableServiceTests, bootVarAuthenticationRemove) - 264123 ms
  TEST(SmmVariableServiceTests, bootVarAuthenticationSetAllKeys) - 422567 ms
  TEST(SmmVariableServiceTests, bootVarAuthenticationDisabled) - 48211 ms
  TEST(SmmVariableServiceTests, privAuthVarSetAndGet) - 344313 ms
  TEST(SmmVariableServiceTests, checkMaxVariablePayload) - 2539 ms
  TEST(SmmVariableServiceTests, setSizeConstraint) - 5803 ms
  TEST(SmmVariableServiceTests, enumerateStoreContents) - 23270 ms
  TEST(SmmVariableServiceTests, readOnlyConstraint) - 15856 ms
  TEST(SmmVariableServiceTests, runtimeStateAccessControl) - 28112 ms
  TEST(SmmVariableServiceTests, getVarSizeNv) - 13257 ms
  TEST(SmmVariableServiceTests, getVarSize) - 5610 ms
  TEST(SmmVariableServiceTests, setAndGetNv) - 20434 ms
  TEST(SmmVariableServiceTests, setAndGet) - 6909 ms

  OK (26 tests, 26 ran, 204 checks, 0 ignored, 0 filtered out, 1948197 ms)
  ```

## smmgw-internal-crypto

Verify the SmmGW SP (UEFI Variable Services) when SmmGW is not using the psa-crypto SP.

Build an end-to-end integration using `optee/build` and execute relevant tests on the target platform

Notes:
  * UEFI variable authentication is enabled.

make flags:
  ```
  MEASURED_BOOT=n \
  SPMC_TESTS=n \
  TS_SMM_GATEWAY=y \
  TS_UEFI_TESTS=y \
  DEFAULT_SP_CONFIG=default-sp \
  SP_PACKAGING_METHOD=fip \
  TS_UEFI_INTERNAL_CRYPTO=y
  ```

SP deployment configuration:

  | sp-name | binary format | packaging | notes |
  |---------|---------------|-----------|-------|
  | psa-its | raw-binary           | fip  | Uses the RAM buffer storage backend.      |
  | psa-ps  | raw-binary           | fip  | Uses the RAM buffer storage backend. Not connected to other SPs. |
  | psa-crypto | raw-binary           | fip  | Not connected to smmgw.      |
  | logging | raw-binary           | fip  |       |
  | blk | raw-binary           | fip  | Not connected to other SPs.      |
  | smmgw | raw-binary           | fip  |       |

### Tests

Executed tests and test output is the same as for the `psa-ts-embedded` configuration.
