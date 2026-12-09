# READ_LOGS Grantor — KernelSU Next module

## Install

1. KernelSU Next manager -> Modules -> Install from storage -> pick this zip.
2. Either reboot, **or** tap the module's **Action** button to apply
   immediately (this also restarts MacroDroid once so a running logcat
   reader picks up the grant).
3. In MacroDroid, logcat triggers now work with no dialog.

## Add more apps (e.g. Tasker)

Edit the `PACKAGES=` line at the top of `service.sh`, `action.sh` and
`uninstall.sh` inside `/data/adb/modules/readlogs-grant/`, e.g.:

    PACKAGES="com.arlosoft.macrodroid net.dinglisch.android.taskerm"

## How it works

Since Android 13, `LogcatManagerService` gates logcat access behind the
per-UID `READ_LOGS` appop and shows the consent dialog when it is in its
default mode. This module runs at boot (`service.sh`) and executes:

    pm grant <pkg></pkg> android.permission.READ_LOGS
    appops set --uid <pkg></pkg> READ_LOGS allow

With the appop set to `allow`, log access is auto-approved silently.
The grant normally persists, but app/OS updates can reset it — running
it on every boot makes it stick permanently.

Uninstalling the module reverts the appop/permission to default
(best effort, via `uninstall.sh`).
