# Editorial Review — showroom-troshka-cclm (all modules)

> **Round 2 applied (content restoration):** C3 and C4 fixed — all lost hands-on content recovered
> from `7ea7131^` and folded into the 5-page architecture (index + 00–04 only, every task on one
> of the five content pages, subsections independent). H3 fixed by the `02-multicluster.adoc` rewrite.
> Details: 04-ansible regained Credentials, Dynamic Inventory, Alerts/Graphs/Logs, VM Lifecycle,
> Patching, and Hot-Plug hands-on sections (from `04-day-to-day-ansible.adoc`, ~660 lines, all 70
> `module-01-day-to-day/` images verified present) plus a Lab Wrap-Up (from `conclusion.adoc`);
> 02-multicluster regained Verify Sync Controllers, the full CCLM/MTV walkthrough, and Known Issues
> (from `12-verify-sync.adoc`, `13-cclm-concepts.adoc`, `15-known-issues.adoc`), with the duplicated
> paragraphs, empty ACM section, NFS/iSCSI diagram, and orphaned `*Topics Covered*` line replaced;
> 01-advance regained Real World Scaling (from `07-real-world-scaling.adoc`, "Remove this page-RC"
> marker dropped) and the Scale-to-the-Moon discussion scenarios (from `16-scale-to-the-moon.adoc`);
> index.adoc regained the Cluster Terminal section (from `02-terminal.adoc`) and an Acronyms
> reference (from `glossary.adoc`). Nav rewritten for the restored anchors. Small typos fixed in
> restored text (authenication, vms-app-day2, Restrat, menut, Password missing colon).
> Verified: build **0 errors** (31 warnings, all expected attribute injections); every image path
> referenced by restored content exists; all rendered nav links resolve; built site is exactly
> 6 pages (index + 00–04).
> **Still open:** H4–H7, M1–M10 (except M2 partially: single nav label now), L1–L5.
>
> **Round 1 applied (refs / nav / build):** C1, C2, C4-part (all dead xrefs), C5, H1, H2 are fixed.
> `nav.adoc` rewritten to the 6 real pages; `04-ansible.adoc` xrefs retargeted in-page, 4 dead "Go to" links
> and the Monitoring & Alerts table row removed, 7 broken `exercise5/` image macros removed;
> `index.adoc` 02-terminal sentence removed; `01-advance.adoc` Next Steps xref retargeted.
> Verified: Antora build now logs **0 errors** (was 109); all rendered nav links resolve.
> Committed as `09c3f04` on `more-edits`.

**Scope:** full lab manual — `index.adoc`, `00-basics.adoc`, `01-advance.adoc`, `02-multicluster.adoc`, `03-security.adoc`, `04-ansible.adoc`, `nav.adoc`, `site.yml`
**Verified by:** full Antora build (`npx antora@3.2.3 site.yml`) — build exits 0 but logs **109 errors** (unresolved xrefs/images). Link checker + nav audit run against all 6 pages.
**Context:** no `publishing-house/spec` in this repo, so SA-1/SA-2 (outline coverage, objectives) are checked against what the content itself promises (intro lists, nav, index "What Content is Covered").

## Root cause of most findings

Commit `7ea7131` ("Restructure lab guide into section pages 00–04") deleted 17 per-topic pages and consolidated them into `00`–`04`, but `nav.adoc`, `README.md`, and parts of `04-ansible.adoc`/`index.adoc` were never updated. Several deleted pages were never merged into the new section pages, so their content is gone, not just unlinked.

---

## CRITICAL

### C1. nav.adoc references 17 deleted pages (66 broken nav entries)
Every nav entry below points to a page that no longer exists. Antora logs an error for each and renders the entries as dead links in the built site (verified in `www/www/modules/index.html`).

`glossary.adoc, 01-core.adoc, 01-environment.adoc, 02-terminal.adoc, 03-vm-basics.adoc, 04-day-to-day-ansible.adoc, 05-live-migration.adoc, 06-resource-management.adoc, 07-real-world-scaling.adoc, 08-hot-plug.adoc, 09-affinity.adoc, 10-descheduler.adoc, 11-fencing.adoc, 12-verify-sync.adoc, 13-cclm-concepts.adoc, 14-cclm-with-acm.adoc, 15-known-issues.adoc, 16-scale-to-the-moon.adoc, conclusion.adoc`

The nav is effectively two navs concatenated: the new 00–04 structure (lines 1–38) plus the entire old per-topic nav (lines 39–104). Also produces duplicate nav labels ("Security & Compliance" ×2, Basics/Live Migration/Ansible sections duplicated).
**Fix:** rewrite nav.adoc to the 6 real pages; restore or drop the lost sections (see H1).

### C2. 04-ansible.adoc — 15 xrefs to deleted `04-day-to-day-ansible.adoc`, 1 to `01-core.adoc`
Lines 37, 50–53, 64–80, 111, 138, 164, 189, 401, 411, 418, 442. The page's **Prerequisites**, **Learning Path**, **Quick Reference** table, and every "Go to section" link resolve to nothing. Note the staged working-tree change already removes 4 of these — same cleanup needs to finish everywhere.

### C3. 04-ansible.adoc has no hands-on AAP content, but promises it
The intro, index.adoc ("Create dynamic inventory from OpenShift VMs", "Automate VM lifecycle", "Patch VMs", "Hot-plug resources") and nav all promise AAP hands-on work. The actual hands-on content (dynamic inventory setup, VM management playbooks, alerts/graphs/logs — anchors `#dynamic_inventory`, `#vm_mgmt_power`, `#vm_mgmt_hp`, `#alerts_graphs_logs`) lived in the deleted `04-day-to-day-ansible.adoc` and was **never migrated**. What remains is generic overview prose + playbook-pattern sketches + the "5.1 features" section (see H5). Restore from git history: `git show 7ea7131^:content/modules/ROOT/pages/04-day-to-day-ansible.adoc`.

### C4. Lost hands-on content for the lab's headline feature (CCLM)
`13-cclm-concepts.adoc` (MTV UI, providers/maps, seed VM, migration plan, verify on destination) and `12-verify-sync.adoc` were deleted; `02-multicluster.adoc` replaced them with **concept text only — zero hands-on steps** for cross-cluster migration, in a lab whose title is "Cross-Cluster Live Migration". Also gone entirely: Real World Scaling (07), glossary, conclusion, 15-known-issues, 16-scale-to-the-moon. The `images/module-02-real-world-scaling/` and `images/conclusion/` assets still exist but nothing references them.
**Fix:** `git show 7ea7131^:content/modules/ROOT/pages/13-cclm-concepts.adoc` etc., then fold into `02-multicluster.adoc` (or restore as standalone pages).

### C5. 04-ansible.adoc — 7 broken images
`exercise5/hotplug-disk-new.png`, `hotplug-nic-new.png`, `disk-serial-number.png`, `storage-migration-5-1.png`, `cloud-init-generator.png`, `network-qos.png`, `migration-progress-modal.png` (lines 466, 493, 527, 545, 599, 635, 707). Directory `images/exercise5/` does not exist. Each renders as a broken-image box mid-exercise.

---

## HIGH

### H1. 01-advance.adoc leftover "Next Steps" points at deleted page (line 1720)
`xref:05-live-migration.adoc[Live Migration]` — the module then tells the reader to "Start with Live Migration" *after* finishing the module that contains it. Section reads as a leftover from the old multi-page structure.

### H2. index.adoc xref to deleted `02-terminal.adoc` (line 109)
The dual-cluster terminal page ("source"/"destination" contexts) is gone but is the entry point for all multi-cluster CLI work in modules 02–04.

### H3. 02-multicluster.adoc structural defects
- Line 182: `=== *Add Governance from ACM*` — empty section, no content.
- Lines 157–166 vs 168–178: "Cross Cluster Live Migration **without** ACM" contains the ACM *benefits* list, then "Discover Destination Cluster" repeats the same paragraph verbatim. Neither has steps.
- Line 145: orphaned `.*Topics Covered*` with no list after it, wedged under "Performance Considerations".
- Line 108: architecture diagram says shared storage "(NFS/iSCSI/etc)" — the lab environment uses **shared external Ceph via ODF** (per index.adoc). Diagram contradicts the environment.

### H4. 03-security.adoc student-run command is invalid (lines 394–398)
`oc get compliancecheck -A --as=system:admin …` — there is no `compliancecheck` resource (the CRD is `compliancecheckresults`); `--as=system:admin` impersonation will be denied for a normal admin; the column paths (`.status.checkStatus`, `.status.severity`) don't match the CRD. The block is `role=execute`, so every student hits an error. Verify against the Compliance Operator docs and fix resource/fields.

### H5. 04-ansible.adoc "New in OpenShift Virtualization 5.1" — version doesn't match reality
The lab environment runs OpenShift Virtualization **4.22.12** (index.adoc). Red Hat's latest published OpenShift Virtualization is **5.0** (GA Nov 2026; docs version list shows 5.0 / 4.22 / …, no 5.1). As written, the section claims features from a version that (a) isn't published and (b) isn't what students are running. Re-verify each feature (declarative hotplug GA, disk serial numbers, storage class migration, cloud-init generator, network QoS, MAC spoof filtering, migration progress modal) against the actual running release's notes and retitle accordingly.

### H6. 04-ansible.adoc playbook patterns contain wrong tech
- Pattern 1 (lines 196–234): invalid Ansible — a play (`- name: Configure guest OS` / `hosts:`) nested inside another play's `tasks:`. As written it will not parse.
- Pattern 3 (line 283): `community.vmware.vmware_guest_info` — a **VMware vSphere module** in an OpenShift Virtualization lab. Also hot-plug by patching `domain.cpu.cores` via `k8s: state: present` does not hot-plug; and `current_cpu_utilization` / `new_cpu_count` are never defined.
- Line 337: `oc create serviceaccount aap-automation -n openshift-virt` — the CNV namespace is `openshift-cnv`; `openshift-virt` doesn't exist by default.

### H7. 01-advance.adoc mis-teaches eviction fundamentals (line 1299)
"The default behavior when a node starts to feel pressure … is to kill running workloads … It does this by using the kube-descheduler" — default Kubernetes/OCP pressure response is **kubelet eviction**, not the descheduler (which isn't installed by default). The webhook/eviction-grace story later in the section is fine; the framing sentence needs correction.

---

## MEDIUM

| # | Where | Finding |
|---|-------|---------|
| M1 | index.adoc line 3 | Typos: "Advance Cluster Managment (ACM,)" → "Advanced Cluster Management (ACM)"; "Advance Cluster Security" → "Advanced Cluster Security" (also line 9, 11). |
| M2 | index.adoc line 1 + antora.yml | Three names for the lab: page title "Environment", nav label "Overview", welcome text "Beyond the Basics: Operationalizing Red Hat OpenShift Virtualization", `antora.yml` title "Operationalizing OpenShift Virtualization with CCLM". Pick one, especially since the environment content (clusters, networks, storage) now lives on the *start page* titled "Environment". |
| M3 | 01-advance.adoc line 430 | "Prior to the release of OpenShift 4.21, based on Kubernetes 1.21" — wrong pairing (OCP 4.21 ≈ Kubernetes 1.34; the module's own node output shows `v1.34.6`). Verify the actual GA point of native node swap and fix the version. |
| M4 | 01-advance.adoc line 1441 | "the default descheduling interval is … every 10 minutes" — the config shown earlier (line 1386) is `deschedulingIntervalSeconds: 3600`. |
| M5 | 01-advance.adoc line 635 | Stray `===` line (empty section heading) right before "== Hot-Plug"; also lines 748–750 duplicate the pod-list table header inside one output block. |
| M6 | 01-advance.adoc | VM name inconsistencies: `hot-plug-vm1` vs `hot-plug-vm-1` (654 vs 847), `dynamic-schedule-vm1` vs `dynamic-schedule-vm-1` (1336 vs 1340), `fencing-vm1` vs `fencing-vm-1` (1609 vs 1709). Pick the seed project's real names. |
| M7 | 01-advance.adoc lines 943–949 | "Using `oc label` is ephemeral … applied directly to the virt-launcher pod" — imprecise: it depends whether you label the VM (persists on the object, doesn't propagate to the pod) or the VMI (lost at restart). State which object. |
| M8 | 01-advance title/line 5, index line 41 | "Advance Operators" / "Advance" → "Advanced Operators". |
| M9 | Docs links (RS-2) | Links pinned to OCP 4.18 (03-security line 78), 4.20/4.21 (01-advance lines 432, 461) while env is 4.22 — update to the current doc set. |
| M10 | nav.adoc line 31 | "New in OpenShift Virtualization 5.1" nav entry (see H5). |

## LOW

| # | Where | Finding |
|---|-------|---------|
| L1 | 00-basics.adoc line 84 | Steps tell students to click the `affinity` project before that project is ever introduced (it belongs to the Affinity module). |
| L2 | 00-basics.adoc line 228, 01-advance line 1724 | "advance module" → "advanced module". |
| L3 | README.md | "Layout" section still documents the deleted per-topic pages (01-environment, 02-terminal, 12-verify-sync, 13-cclm-concepts…). |
| L4 | All modules | No per-module duration estimates (SA-3) — worth adding a "Estimated time" line per module now that everything is consolidated into long section pages (00–04 are 200–1700 lines each). |
| L5 | Repo hygiene | `.DS_Store` tracked and modified; `images/old/` and unused `module-02-real-world-scaling` assets; `showroom-troshka-cclm.code-workspace` committed inside `pages/`. |

## Notes (not defects)

- The `skipping reference to missing attribute: openshift_cluster_console_url` warnings are expected — showroom/Troshka injects those attributes at deploy time.
- Antora with `url: ./` builds the checked-out branch only (currently `more-edits`). Troshka pins the ref at deploy, so this is fine, but remember local builds reflect whatever branch is checked out.

## Spec alignment summary

| Check | Status | Notes |
|-------|--------|-------|
| SA-1: Outline coverage | N/A | No PH spec in repo; coverage checked against in-page promises — fails (C3, C4). |
| SA-2: Learning objectives | PARTIAL | Every module has Goals/What You'll Learn; objectives in 02 and 04 have no corresponding hands-on content. |
| SA-3: Duration alignment | NOT TRACKED | No durations anywhere (L4). 01-advance is ~1,700 lines — likely 2–3 hours alone. |
| SA-4: Cross-module consistency | PARTIAL | VM names (M6), storage story (H3 diagram vs Ceph), version claims (H5, M9). |
| RS-1: Product names | FAIL | "Advance(d) Cluster Managment/Security/Operators" typos (M1, M8). MTV, RHACS, RHACM, ODF usage otherwise correct. |
| RS-2: Version consistency | FAIL | CNV "5.1" vs env 4.22.12 (H5); doc links pinned to 4.18–4.21 (M9); "OCP 4.21 ≈ K8s 1.21" (M3). |

## Summary

- **Critical:** 5 (C1–C5)
- **High:** 7 (H1–H7)
- **Medium:** 10 (M1–M10)
- **Low:** 5 (L1–L5)

## Recommended first actions

1. Decide the fate of the deleted pages: restore (`git show 7ea7131^:<path>`) and fold the hands-on content (CCLM/MTV, Ansible/AAP, Real World Scaling, glossary, conclusion) into the 00–04 structure — or consciously drop them and update index/nav/README to match.
2. Rewrite `nav.adoc` for the final page set.
3. Fix or delete the "New in OpenShift Virtualization 5.1" section (H5) and its 7 images (C5).
4. Correct the 03-security compliance command (H4) and the 04-ansible playbook patterns (H6).
