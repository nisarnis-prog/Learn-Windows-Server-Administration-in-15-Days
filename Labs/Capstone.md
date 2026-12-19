# Capstone project

### Objective
Deliver a fictional finance department file service on FS01 with scoped access and demonstrated recovery.

### Implementation
1. Confirm FS01 naming, DNS and time and document the E: volume. Export role and ACL baselines. Keep an independent console path.
2. Create Finance on E:, assign Readers and Editors at the share and NTFS layers, and record inheritance. Test read and edit from CLIENT01 and verify an unrelated user is denied.
3. Apply a trial soft quota. Use disposable files to trigger the threshold, check the event, and remove those files. Document whether hard enforcement would be appropriate.
4. Back up Finance to a separate destination and restore a test file to a different folder. Compare its known hash and access. Test Previous Versions as a separate recovery path if configured.
5. Disable one intended test permission in the isolated lab. Diagnose using DNS, port/service status and effective ACL checks, then restore the recorded permission. Save before/after logs and the pilot/control results.

### Acceptance and rollback
Confirm standard-user access, control-user denial, logged quota evidence and a verified recovery file. Record patch baseline and approved remoting method. Restore the test ACL and quota, remove only the lab share after confirming sessions have ended, and retain independently verified copies of any needed data.
