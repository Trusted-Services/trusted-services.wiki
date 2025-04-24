# Problem Overview
Increased use of virtualisation for segmenting device software is creating a need for a way to share use of the RPMB (Replay Protected Memory Block) partition available in many system flash devices.  RPMB is a security feature in storage devices (like eMMC and UFS) that provides a secure, authenticated area for storing data, protecting it from replay attacks and unauthorised modifications.  RPMB is an important hardware resource for achieving product security goals by offering a cost-effective and robust solution for secure storage.  

RPMB support on Arm is currently characterised by proprietary implementations where a TEE, (e.g. OP-TEE) manages the entire RPMB partition with no option for sharing RPMB between different users.  With increased software complexity, use of virtualisation is becoming more common as a way of segmenting system software between separate security domains.  In the same way that normal flash storage is organised as a set of independently managed partitions, a way to sub-partition a physical RPMB partition will extend a segmented software architecture to a similarly segmented view of RPMB. 

For SoCs that support secure-world virtualization (S-EL2), platform integrators have greater flexibility to combine arbitrary sets of secure partitions in order to support firmware capabilities that meet product needs.  Where different secure partitions manage their own block-level storage, the ability to assign ownership of regions of RPMB allows secure partitions to be combined without awkward interdependencies. 

Some examples of independent RPMB users could be:
* Early stage boot loader (Anti-rollback counters)
* FWU Agent (Protected FWU metadata)
* OP-TEE (TEE internal secure storage)
* Trusty (Tamper proof storage)
* StMM (Block storage for UEFI variables)
* fTPM (For NV state)

By decoupling ownership of RPMB from any particular TEE, platform integrators will have more flexibility to compose alternative firmware configurations to meet different product requirements.  In today's solutions, the coupling extends to the use of a TEE-specific transport for sending RPMB commands to the host kernel.  By standardizing on a common transport protocol, the need for TEE-specific RPMB command handling in the host kernel can be eliminated.  Thanks to a relatively new VIRTIO RPMB protocol, the even newer virtio-msg-ffa transport, together with extensions to Arm's FF-A standard, there is now the opportunity to build a standards-based solution that can offer the prospect of compatibility between a single kernel RPMB module and alternative senders of RPMB commands.

# Beyond Shared RPMB Access
In addition to RPMB access, UFS, eMMC5.1 and some NVMe SSD devices support authenticated commands related to the following security features:
* Password lock where access to user data is blocked until an authorization value is presented via a standard command.
* Flexible write protection, where write access needs to be enabled using an authenticated command.

These security features can potentially be used in conjunction with device firmware to implement security measures such as:
* Locked user partitions, where access to data is only possible after unlocking using an authenticated command that carries a valid authorization value. 
 Protects against an attempt to remove the flash chip and read user data using a different host.  The decision to unlock flash during boot can consider the security state of the device to further defend against tampering.
* Write-protect boot partitions to prevent a DoS attack that involves corrupting the boot loader.  Where A/B updates are supported, handling of a request to allow writes to install an update can restrict changes to the active image.

Although a combination or firmware and hardware has the potential to implement the above features, Arm based platforms that use TF-A with OP-TEE do not take advantage of the full set of security features available.

# Trusted Services RPMB Support
Development work is currently in progress under the Trusted Services project (trustedfirmware.org) to implement a standalone secure partition (SP) that brokers access to an RPMB partition.  The SP implements a service interface, reached via FF-A, that presents a conventional block device abstraction.  Clients may claim contiguous ranges of blocks to form sub-partitions of the RPMB partition.  The SP is responsible for:

* Managing sessions with different clients where regions of storage are bound to specific clients.
* Access control for block requests originating from different clients.
* Maintaining the RPMB write counter.
* Signing RPMB requests.
* Sending requests to a normal world broker.
* Handling errors related to failed requests.

As a proof-of-concept, the current implementation uses a proprietary RPC protocol to communicate with the normal world broker.  There is currently no support for sending authenticated commands other than those used for RPMB access (i.e. control over password locking and write protection features in flash devices is not supported).

Clients may discover the availability of the block storage service using an FF-A based discovery protocol.

The Trusted Services project is structured to facilitate component-level reuse by downstream projects.  If, for example, it is necessary for OP-TEE (or any other TEE) to maintain a standalone configuration that does not depend on the block storage SP, components from the Trusted Services project can be incorporated into an OP-TEE build to integrate the common RPMB access code.

# VIRTIO RPMB
To promote interoperability between different RPMB owners and the host endpoint that brokers RPMB commands, it is proposed that the solution will use the VIRTIO RPMB protocol using a suitable VIRTIO transport.  One or more RPMB partitions will be represented by a set of corresponding virtio-rpmb devices, present under the host OS.  For commands sent from secure world, the virtio-msg-ffa transport will be used.  The long term goal will be to remove reliance on TEE specific kernel drivers related to RPMB access.  By conforming to the standard VIRTIO layering, alternative transports may be used to allow an RPMB owner to be located in an alternative execution environment e.g. Realm or pVM.

# Community Engagement
Sharable RPMB will be most relevant on SoCs with S-EL2 support and where a Secure Partition Manager such as Hafnium is integrated into platform firmware.  To seek contributors and promote adoption, the tentative plan is to introduce the topic to Linaro members and other Arm partners who are likely to have an interest.  Some goals will be:

Availability of a standards-based normal-world RPMB command broker (likely to use virtio-rpmb).
Shared access to RPMB via a block storage SP (Trusted Services).
Add support to clients e.g.:
* OP-TEE
* fTPM SP
* StMM
* Extend service interface to support non-RPMB operations related to password locking and write protection.

## Collaboration Areas
Potential areas for collaboration:
* Develop threat model to get a common view of required mitigations.
* Review public interface presented by the Block Storage service - will be used by different clients.
* Develop test strategy to support platform integrators.
* Documentation to help platform integrators.
* Develop position on boot-time configuration of RPMB sub-partitions.