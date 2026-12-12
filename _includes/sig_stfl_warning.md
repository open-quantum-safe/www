{: .warning-title }
> Key generation and signing are for experiments only
>
> The stateful key generation and signing code in liboqs is intended only for research and non-production experiments, and should be used with extreme care.  It is disabled by default and is only built with the `OQS_HAZARDOUS_EXPERIMENTAL_ENABLE_SIG_STFL_KEY_SIG_GEN` build option.  The OQS team explicitly discourages enabling this option and may remove it in future releases.
>
> The security of XMSS and LMS depends on never signing twice with the same secret key state.  If a state is reused, for example after restoring a backup, copying a key file, or signing from two processes at once, the secret key can be revealed to an attacker, who can then forge signatures.  Keys stored in a file system are especially at risk of this.  NIST recommends that stateful key generation and signing be done only in hardware security modules.
>
> Signature verification does not carry these risks.
