# IRE Linux Offline SSM Recovery — Validated PoC and Fairview Integration Guide

**Version:** 1.0 | **Checkpoint:** 02 December 2026 | **Classification:** Engineering handover / sandbox only  
**Status:** Home-lab EBS infrastructure round-trip **PASS**; SSM Agent break/fix **NOT TESTED**; enterprise deployment **NOT VALIDATED**.

> **Provenance.** This handover is based on the supplied execution transcripts and discussed code excerpts through Git commit `08dd1f4`. It is **not** a full checkout or independent source audit of the user's repository. Source-file paths are observed from transcripts; example files shipped in `fairview-starter/` are **new proposed code**, not claimed to exist in the validated branch.
>
> **Security.** The sample lab identifiers below are historical disposable-lab values. Never use them in Fairview execution. Do not include secrets, credentials, customer server identities, Commvault payloads, or actual KMS key ARNs in this document when shared externally.

## 1. Executive summary

The home-lab proof of concept validated a controlled Amazon Linux 2023 EC2 root-volume recovery using a second SSM-managed helper instance. A persisted S3 operation record, permanent per-target claim, exclusive execution lock, explicit approvals, rollback snapshot, and EBS/EC2 live checks surrounded each mutation. The target was stopped; its root EBS was detached, attached to a helper in the same Availability Zone, positively identified by Nitro NVMe serial, mounted XFS read-only for SSM Agent inspection, unmounted, detached from the helper, returned to the original target, booted, and validated by a successful SSM Run Command. S3 finished at `RecoveryValidated`.

**Scope boundary:** The recovered SSM Agent binary and service were already present, enabled, and healthy. No package replacement, offline systemd repair, registry reset, or simulated broken-agent scenario occurred. This is a **validated infrastructure recovery procedure**, not yet a validated *SSM Agent remediation procedure*.

### 1.1 Evidence-based results

| Control / milestone | Evidence / outcome |
|---|---|
| Target shutdown | EC2 stopped and S3 progressed to `TargetStopped` |
| EBS detach and helper attach | Original root detached; attached to helper as `/dev/sdf`, Nitro guest `/dev/nvme1n1` |
| Device validation | Matched EBS serial `vol0255db6b74a3f1764`; helper root remained `/dev/nvme0n1` |
| Offline filesystem | AL2023 XFS root `/dev/nvme1n1p1`; mounted `ro,nouuid,norecovery`; no offline modification |
| Agent inspection | `amazon-ssm-agent` 3.3.5828.0 installed, service enabled, logs reviewed; no confirmed fault |
| Helper detach | Unmount verified via SSM; root EBS detached from helper |
| Original root restoration | Reattached to original stopped EC2 at `/dev/xvda` |
| Restored EC2 boot | EC2 system/instance checks both `ok`; SSM `Online` |
| Functional acceptance | SSM Run Command succeeded (`ResponseCode=0`) and verified root EBS serial |
| Terminal persistence | S3 operation `RecoveryValidated`, execution lock retained |
| Last Git commit | `08dd1f4` — `feat: finalize validated Linux infrastructure recovery` |

### 1.2 Retained lab checkpoint — do NOT replay

| Item | Value |
|---|---|
| Branch | `feature/commvault-linux-offline-ssm-recovery` |
| Lab account / region | `781436988948` / `us-east-1` |
| Operation / execution | `irelabssm190-001` / `irelabssm190-execution-001` |
| Original target | `i-07020e4d0af6d0a84` — running, SSM Online |
| Helper | `i-01ef5d069ba7732fd` — running at checkpoint |
| Root volume | `vol-0255db6b74a3f1764` — attached to target at `/dev/xvda` |
| Rollback snapshot | `snap-0d0f79d7888b349f7` — retain |
| S3 bucket | `ire-recovery-integration-781436988948-1796070329` |
| Operation key | `ire/recovery-operations/irelabssm190-001.json` |
| Claim key | `ire/recovery-operations/claims/781436988948/us-east-1/i-07020e4d0af6d0a84.json` |
| Execution lock key | `ire/recovery-operations/execution-locks/781436988948/us-east-1/irelabssm190-001.json` |
| Terminal phase | `RecoveryValidated` |
| SSM acceptance command | `8fb5c575-a49f-4048-87b2-80e2e7aca76b` |
| EBS `DeleteOnTermination` | **false after reattach**; originally true; intentionally unresolved lifecycle decision |

**Safety warning:** An S3 `RecoveryValidated` record is terminal for this run; do not rerun stop/detach/attach/start/finalize tasks against these same resources. The retained execution lock and target claim are not automatically released or recycled.

## 2. Architecture

```mermaid
flowchart LR
  C[Commvault recovery output] --> I[IRE recovery inventory contract]
  I --> A[AAP job execution]
  A --> S[S3 operation and claim]
  A --> L[S3 execution lock]
  A --> E[Recovery target EC2]
  A --> H[SSM-managed helper EC2]
  E --> V[Recovered encrypted root EBS]
  V --> H
  H --> D[Offline inspection and repair]
  D --> V
  V --> E
  E --> Q[EC2 and SSM validation]
  Q --> S
```

*The arrow sequence is conceptual; **only one EC2** owns the root EBS attachment at a time. The Commvault adapter and offline repair in the diagram remain future integration/implementation steps.*

**Ownership boundaries:** Commvault provides the recovery workload/volume evidence and restore completion. IRE automation consumes the verified output, owns the offline repair orchestration and S3 recovery record, and must not modify source production backups. AWS EC2/EBS/KMS govern actual volume ownership and encryption. AAP runs approved workflows using tightly scoped credentials.

**Network:** Target and helper must be in the same AZ to exchange a regular EBS volume. Helper requires access to Systems Manager endpoints and the relevant AWS APIs from its authorized environment, ideally private endpoints. No SSH access is required. Recovery workloads and clean administrative identity can remain logically separated in the IRE topology; do not create blanket cross-VPC AD dependency solely to perform SSM recovery.

## 3. Source / repository reference

Observed repository paths:

```text
collections/ansible_collections/ire_platform/aws/
  plugins/modules/
    recovery_operation_record.py
    recovery_operation_update.py
    recovery_target_claim.py
    recovery_execution_lock.py
    ssm_helper_run_check.py
  roles/recovered_linux_offline/tasks/
    operation_reconcile.yml
    operation_reconcile_classify.yml
    recovery_state.yml
    recovery_phase.yml
    recovery_safety.yml
    recovery_snapshot_assertions.yml
    shutdown_execute.yml
    root_volume_detach.yml
    root_volume_attach_helper.yml
    reconcile_helper_attachment.yml
    root_volume_detach_helper.yml
    root_volume_restore_target.yml
    start_restored_target.yml
    finalize_recovery.yml
playbooks/recovery/
  execute_linux_recovery_shutdown.yml
  execute_linux_root_detach.yml
  execute_linux_helper_attach.yml
  reconcile_linux_helper_attachment.yml
  execute_linux_helper_detach.yml
  execute_linux_root_restore.yml
  execute_linux_restored_target_start.yml
  finalize_linux_infrastructure_recovery.yml
  tests/
```

**Code warnings:** The observed `execute_linux_*` files embed disposable lab identifiers and look up workstation AWS CLI credentials using `lookup('pipe', 'aws configure export-credentials ...')`; **they must not be launched unchanged in Fairview**. Production code needs neutral inputs and AAP credential injection, not hardcoded workload IDs, local CLI credentials, or home-lab bucket names. The installed `amazon.aws` collection also reported an Ansible 2.16.3 support warning and a missing Python `packaging.version` package; pin a supported EE and test its contents.

### 3.1 Observed custom-module contracts

| Module | Behavior and guard |
|---|---|
| `recovery_operation_record` | S3 operation create/read; operation identity and phase retained |
| `recovery_target_claim` | Per-target exclusive claim, conditional S3 create; not reclaimed during run |
| `recovery_execution_lock` | Per-operation `read/acquire/verify`; exact execution ID; no release or takeover implemented |
| `recovery_operation_update` | Conditional S3 `PutObject IfMatch` using quoted ETag and expected phase; invalid transitions fail |
| `ssm_helper_run_check` | Checked helper SSM execution for root-context command delivery (previously tested) |

These constitute application-level concurrency guards, **not a guarantee of linearizable infrastructure operation** if other actors can modify EC2/EBS. Strict IAM scoping and operation reconciliation remain required.

### 3.2 Persisted phase and AWS physical state are distinct

Observed S3 phases: `Prepared → StopRequested → TargetStopped → HelperAttached → RecoveryValidated`; `RootDetached` was added to transition validation, but the first live run reconciled directly from `TargetStopped` to `HelperAttached` after AWS attachment had already completed. Read-only AWS classification uses `TargetRunning`, `TargetStopped`, `DetachedAvailable`, `HelperAttached`, or `ManualInterventionRequired`.

**Current gap:** The return path has no explicit persisted `HelperDetachRequested`, `RootAvailable`, `TargetReattached`, `StartRequested`, or `SSMVerified` checkpoints. RecoveryValidated means confirmed end-to-end infrastructure validation, **not proof of SSM Agent repair**. Subsequent runs should use request / observe / confirm checkpoints, reconcile live state after interruptions, and avoid blindly repeating a mutation.

## 4. Validated execution procedure (home-lab)

The following is **a description of completed operations**, not an instruction to replay the terminal run.

| Order | Operation | Verified safeguard / evidence |
|---|---|---|
| 1 | Prepare disposable target and SSM helper | Same AZ, known VPC/account, running helper, target initial state |
| 2 | Validate rollback snapshot | Snapshot completed, encrypted, owned by expected account, source volume and operation tags match |
| 3 | Create persisted operation / target claim / execution lock | S3 conditional creation, target/execution identity; explicit approval |
| 4 | Stop target EC2 | Exact attachment `/dev/xvda`, target identity, lock; phase request then stopped confirmation |
| 5 | Detach root EBS | Target stopped, exact volume attachment, IAM DryRun, EBS becomes `available` |
| 6 | Attach to helper | Same AZ, helper running, device name free, exclusive attachment, AWS `/dev/sdf` |
| 7 | Identify physical disk | Nitro NVMe `/sys/block/*/device/serial` equals expected EBS volume ID |
| 8 | Inspect read-only XFS | UUID collision required `ro,nouuid,norecovery`; no repair or write performed |
| 9 | Check SSM Agent | Binary, unit, enablement link, package, logs; no confirmed fault |
| 10 | Reconcile S3 | `HelperAttached` conditional `IfMatch`, lock/claim/physical attachment rechecked |
| 11 | Unmount and detach helper EBS | SSM verified no partitions mounted; wait EBS `available` |
| 12 | Restore target root | Stopped target with no root mapping; reattach volume as `/dev/xvda` |
| 13 | Start EC2 | Verified original volume identity and IAM; waited for EC2 health checks |
| 14 | Validate SSM | SSM Online, successful command, active agent, XFS `/`, original EBS serial |
| 15 | Finalize | Existing ownership/lock/snapshot + live EC2/SSM evidence; S3 `RecoveryValidated` |

**Failure rule:** If a mutation is interrupted, record the job ID, AWS volume attachment state and S3 object phase/ETag; do not rerun the same playbook until reconciled. Do not force-detach, terminate the target, or change KMS settings to "make it work."

## 5. Fairview onboarding: prerequisites / approvals

Complete these gates in the organization's approved environment before any mutation:

| Gate | Required evidence / owner |
|---|---|
| Business approval and change scope | Approved sandbox PoC, disposable test target only; named approver and maintenance window |
| Git/SDLC | Use enterprise repo and approved branch/PR path `feature/* → test → development → main`; do not copy personal account credentials or hardcoded lab values |
| AAP runtime | Confirm exact AAP version and controller API, organization, EE, Project, inventory, credentials, runner connectivity and custom collection dependencies |
| IaC ownership | Confirm VPC/subnet/security group/KMS/S3 creation owners; consume external contracts; no Terraform edits to Commvault-owned restore objects |
| Commvault output | Restore-complete acknowledgement; exact target instance ID, root volume ID, root device name, snapshot/copy provenance, OS, AZ and encryption key; classify if restored as new instance or attached volume |
| Network | Helper SSM managed `Online`, EC2/SSM API availability, regional private endpoints/NAT strategy, approved SG egress, same AZ as volume |
| IAM | AAP role can read EC2/EBS/SSM/KMS/S3 and only mutate approved tagged recovery resources; no broad `ec2:*`, `kms:*`, or S3 deletion |
| KMS | Recovery volume CMK enabled/approved; helper root CMK may differ; check key policies, grants, SCP restrictions and relevant IAM permissions |
| Rollback | Encrypted snapshot with verified owner, tags and restore test; explicit data-retention decision |
| Concurrency | Scoped operation ID, permanent target claim, S3 lock, unique execution ID, no competing recovery jobs |
| Evidence | S3 versioning/audit, CloudTrail, sanitized log IDs, command IDs, acceptance result and stop conditions |

### 5.1 Commvault contract (proposed; NOT yet implemented)

Use a JSON artifact supplied by a controlled Commvault-to-IRE adapter. Never assume Commvault can produce each field without validation with the backup team.

```json
{
  "schema_version": "1.0",
  "recovery_operation_id": "ire-sbx-example-001",
  "restore_job_id": "<COMMVAULT_JOB_ID>",
  "aws_account_id": "<IRE_ACCOUNT_ID>",
  "region": "us-east-2",
  "target_instance_id": "<DISPOSABLE_INSTANCE_ID>",
  "root_volume_id": "<RESTORED_ROOT_EBS_VOLUME_ID>",
  "root_device": "/dev/xvda",
  "helper_instance_id": "<HELPER_INSTANCE_ID>",
  "rollback_snapshot_id": "<IRE_ROLLBACK_SNAPSHOT_ID>",
  "expected_volume_kms_key_arn": "<IRE_RECOVERY_CMK_ARN>",
  "restore_status": "completed",
  "approved_change_reference": "<CHANGE_ID>",
  "test_only": true
}
```

**Adaptation:** Use actual region and resource IDs returned by organization APIs; no guessed hardcoded server count, topology or ARNs. AAP consumes this validated contract after gate checks. Client VPN authentication is out of scope for this offline SSM repair; it must not introduce a SAML design dependency unless separately required.

### 5.2 KMS design — different keys can work

The restored EBS volume can remain encrypted under **CMK A**, while the helper's own root volume is encrypted under **CMK B**. Temporarily attaching CMK-A volume to the helper does **not** reencrypt it under CMK B. EC2/EBS needs to use CMK A and create/use the required KMS grants. The execution role, account/SCP permissions and KMS key policy/grants must permit attach and subsequent boot. `AttachVolume --dry-run` alone is not a KMS runtime success test. Validate `describe-volumes` `KmsKeyId`, IAM and key policy and then test actual attach in the sandbox. Source-production KMS dependencies should be minimized by restoring/copying into an IRE-owned CMK when supported by the Commvault workflow and approved by security.

### 5.3 IAM / security policy requirements (permission matrix, not a ready-to-apply policy)

| Principal | Minimum permission families | Important constraints |
|---|---|---|
| AAP execution role | STS identity; `ec2:DescribeInstances`, `ec2:DescribeVolumes`, `ec2:DescribeSnapshots`, `ec2:DescribeInstanceStatus`, `ec2:StopInstances`, `ec2:StartInstances`, `ec2:AttachVolume`, `ec2:DetachVolume`; selected SSM read/send; S3 read/write conditional; relevant KMS ops | Scope mutations by approved IDs/tags/region/account; split discovery and mutation roles where possible |
| S3 operation store access | `s3:GetObject`, `s3:PutObject` for approved operation, claim and lock prefixes | Versioning and encryption; restrict delete; enforce object ownership; S3 `IfMatch` / `IfNoneMatch` conditional writes |
| KMS key-use principal(s) | Relevant `kms:DescribeKey`, `kms:Decrypt`, `kms:CreateGrant`, `kms:GenerateDataKey*` as AWS EBS requires | Use `kms:GrantIsForAWSResource` where appropriate; examine key policy/SCP; CMK A/B may differ |
| Helper instance profile | SSM core managed-node actions; read-only OS-level access via Run Command, with appropriately restricted SSM documents | No inbound SSH; broad KMS permissions not implied merely by attaching encrypted EBS |
| Commvault integration | Restore job/status read and approved handoff output | No blanket access to execute recovery mutations unless explicitly owned |

**Permission design warning:** exact IAM ARNs, tag-condition compatibility, KMS grants and SSM document restrictions must be reviewed with Cloud Engineering and Security. AWS identity-only roles may be involved in EBS KMS operations; do not assert an AAP role alone is sufficient.

## 6. Approved organizational sandbox procedure (staged, not production)

**Stage 0 — Prepare the code and controls (no AWS mutations).** Promote a sanitized enterprise integration branch through the agreed PR process; code review each module and execution environment. Ensure no source references to lab `781436988948`, `us-east-1`, home-lab S3 bucket, hardcoded IDs, workstation AWS CLI calls or personal paths. Populate environment-specific values through AAP credentials and inventory/surveys. Check `ansible-doc` and module versions in the target EE.

**Stage 1 — CaC deploy only read-only AAP discovery.** Use the `fairview-starter/` files from this package, review placeholders and obtain AAP admin approval. Provision a single SCM project, localhost inventory and read-only discovery job template. No recovery workflow, destructive template or actual target mutation is deployed by this sample. See `fairview-starter/README.md`.

**Stage 2 — Read-only AWS/Commvault mapping.** With approved enterprise AWS credentials, run the discovery playbook to check account, region, target, helper, volume, exact attachment, AZ, key IDs and encryption. Validate Commvault restore artifact and rollback snapshot separately. Record findings and refuse mismatches.

**Stage 3 — Controlled infrastructure PoC.** In *a new unique operation on a disposable target*, run reviewed stop/detach/helper attach/inspect/unmount/restore/start/SSM-validation steps. Introduce explicit human approval before each mutation or clearly bounded approved workflow. Capture S3 record/ETag, claim, execution ID, command IDs and snapshots. Do not reuse the terminal lab operation or blindly execute `execute_linux_*` lab playbooks.

**Stage 4 — Actual fault recovery PoC.** Build a separate disposable broken-agent scenario, prove SSM is genuinely offline, establish an independently approved helper command path, perform evidence-driven offline repair and verify post-boot SSM Online/Run Command. Validate multiple AL2023/RHEL layouts as required; don't assume XFS partitions or `/dev/nvme1n1` names.

**Stage 5 — AAP workflow and promotion.** Add request/confirm state transitions, retries/reconciliation, negative tests, approval nodes, RBAC, audit output and change references. Promote after successful sandbox checks and sign-off. Production execution requires separate approval and rollback rehearsal.

## 7. Stop conditions and incident response

Stop immediately and preserve evidence if: wrong account/region; unexpected EBS volume ID, encrypted key ARN, instance IDs or AZ; any extra EBS attachments; target not stopped before root detach; volume attached to another actor; snapshot incomplete or unowned; claim/lock conflict; S3 expected phase or ETag mismatch; a helper device serial mismatch; mounted partitions before detach; unexplained XFS state; failed KMS grant; SSM or EC2 health check failure. Do **not** delete S3 locks, force detach, change volume encryption, terminate EC2, or rerun partial mutations without reconciliation. Keep rollback snapshot until the designated owner accepts recovery.

**Original `DeleteOnTermination` changed:** The lab source root had `DeleteOnTermination=true`; after reattach it was `false`. Decide the final desired setting with the instance owner and enforce it deliberately after recovery. Do not terminate an instance solely to test the flag.

## 8. Outstanding deliverables / completion criteria

| Work item | Current state | Acceptance criterion |
|---|---|---|
| AWS EBS infrastructure round trip | **Passed in lab** | Done for disposable lab scope |
| Persisted S3 finalization | **Passed in lab** | Done for that operation |
| Broken-agent repair | **Not tested** | Inject verifiable failure, repair offline, restore SSM command execution |
| Intermediate return-path persistence | **Partial** | Test interrupted detach/reattach/start; resume without duplicate mutation |
| Filesystem safety in roles | **Partial** | Device serial match, mount state, XFS safety performed by role rather than ad hoc shell |
| Customer-managed KMS A/B | **Not tested** | Cross-key attach and source/destination key policy validation |
| Commvault restore integration | **Not tested** | Validated restore job handoff; safe selection of root volume and snapshot |
| Org AAP CaC | **Starter provided, untested** | Approved project/EE/credential/inventory/JT, read-only job successful |
| RBAC, security & audit | **Partial** | IAM/key/S3/SSM least privilege, approval trace, CloudTrail alignment |
| Docs and negative tests | **In progress** | Runbooks, matrix, evidence, failure-state test reports |

**Overall completion estimate:** ~60% with substantial uncertainty; this is a qualitative engineering estimate, not a numerical burn-down measure.

## 9. Reference links

- AWS EBS/KMS encryption mechanics: https://docs.aws.amazon.com/ebs/latest/userguide/how-ebs-encryption-works.html
- AWS EBS encryption requirements: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption-requirements.html
- AWS EBS encryption examples / changing keys via copy: https://docs.aws.amazon.com/ebs/latest/userguide/encryption-examples.html
- Red Hat AAP 2.5 hardening and CaC: https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5/html-single/hardening_and_compliance/hardening_and_compliance
- AWX / Controller job templates: https://docs.ansible.com/projects/ansible/13/collections/awx/awx/job_template_module.html
- Red Hat CoP AAP CaC: https://redhat-cop.github.io/aap_config_as_code_docs/

## 10. Appendix: Lab commands — read only (for audit, do not point at Fairview)

```bash
# Verify terminal operation (lab only)
aws s3 cp 's3://ire-recovery-integration-781436988948-1796070329/ire/recovery-operations/irelabssm190-001.json' - \
  --only-show-errors | jq '{operation_id,phase,target_instance_id,root_volume_id}'

# Verify lab target state and attached volume
aws ec2 describe-instances --instance-ids i-07020e4d0af6d0a84 \
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,Root:RootDeviceName,Mappings:BlockDeviceMappings}'
aws ec2 describe-volumes --volume-ids vol-0255db6b74a3f1764 \
  --query 'Volumes[].{ID:VolumeId,Encrypted:Encrypted,KmsKeyId:KmsKeyId,Attachments:Attachments}'
```

**Do not paste the commands above into a Fairview VDI:** the IDs are lab-only and included for evidence traceability.
