# sonic-dash-api
# dummy change
This repository hosts the DASH API definition for the SONiC project. The schema of DASH APP DB is at [DASH APP DB](https://github.com/sonic-net/DASH/blob/main/documentation/general/dash-sonic-hld.md#32-dash-app-db) and all entries of DASH APP DB will be encoded as protobuf.

The [Bazel source build](bazel/README.md) generates C++ and Python bindings and
builds native Trixie runtime and debug tar archives for AMD64 and ARM64.

## Merge queue CI

The `master` merge queue validates the combined queue commit with the existing
Bazel AMD64 and ARM64 jobs. Bazel remains optional on ordinary pull requests,
which still run the existing Azure build/test pipeline and EasyCLA verification.

Azure's existing all-branches trigger also includes `gh-readonly-queue/master/*`.
For these queue refs, `Build` is skipped and its dependent `BuildArm` and
`BuildTrixie` stages skip as well. The independent, agentless `MergeQueue` stage
acknowledges the commit so the required `sonic-net.sonic-dash-api` check can
complete successfully, without installing dependencies or building packages.
All other refs retain the existing Azure build behavior.

The GitHub Actions `Bazel merge queue` check passes immediately on pull requests
without waiting for their optional Bazel runs. On merge groups, it requires both
native Bazel jobs to succeed. Failed, cancelled, skipped, or missing Bazel results
fail the gate. The existing 45-minute job timeouts and concurrency are unchanged.

After merging this change, administrators must configure `master`:

1. Keep the existing required `sonic-net.sonic-dash-api` and `EasyCLA` checks.
2. Add `Bazel merge queue` from GitHub Actions as a required status check, not
   the internal `bazel` job. Do not require `Bazel (AMD64)` or `Bazel (ARM64)`,
   which would also make Bazel mandatory on pull requests.
3. Confirm the EasyCLA GitHub App has read access to merge queues and approve any
   pending permission update, following the
   [EasyCLA merge-queue instructions](https://docs.linuxfoundation.org/lfx/easycla/v2-current/configuring-merge-queue-on-github-for-branch-protection).
   Without that permission, its queue check can remain **Expected**.
4. Enable **Require merge queue**. Start with squash merging, build concurrency
   1, minimum/maximum merge size 1, a 90-minute status-check timeout, and
   **Only merge non-failing pull requests** enabled.

These workflow changes do not modify repository settings or app permissions.
Validate a real merge-group run after enabling the queue: Azure should run only
`MergeQueue`, EasyCLA should report its result, and the Bazel gate should wait
for successful AMD64 and ARM64 validation.

## Protobuf Convention

1. File name use underscore case, E.G. `acl_rule.proto`
2. All file except common utility should include and only include one message of entry and one message of its key.
3. Message name of entry use camel case. E.G. `AclRule`.
4. Message name of entry key use the entry name with a fixed postfix `Key`. E.G. `AclRuleKey`.
5. If the value of entry is a list, the item use the entry name with a fixed postfix `Item`. E.G. `RouteTypeItem`.
6. Member variable use underscore case. E.G. `src_addr`.
7. For enumerations type, the enum name use camel case, E.G. `IpVersion`
8. The field of enum use full capital with underscore case, and the enum name use as the prefix for each field. E.G. 
`IP_VERSION_IPV4`

## Redis DB

1. Table name will be full capital with underscore. And the prefix `DASH` and postfix `Table` will be added to entry name. E.G. `DASH_VNET_MAPPING_TABLE`
2. The key message is sequentially joint as the Redis key with colon separator. E.G. `AclRuleKey{group_id=group1, rule_num=3}`, the key of Redis entry will be `DASH_ACL_RULE_TABLE:group1:3`
3. The value is the entry message with the bytes array of protobuf

## GNMI

TODO
