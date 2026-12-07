# Recovering a Deleted Podman Machine Config (`libkrun` on macOS)

When configuration files inside `~/.config/containers/podman/machine/` are accidentally deleted while the VM disk image (`podman-libkrun-arm64.raw`) and SSH keys (`machine` and `machine.pub`) in `~/.local/share/containers/podman/machine/` remain intact, you can regenerate the missing JSON metadata and swap your existing disk back in without losing data.

## 1. Move your existing disk image to a temporary folder
Since both paths are on the same partition, `mv` happens instantly without duplicating the 100 GB file:

```bash
mkdir -p ~/podman-disk-backup
mv ~/.local/share/containers/podman/machine/libkrun/podman-libkrun-arm64.raw ~/podman-disk-backup/
```

## 2. Cleanly shut down the running VM
Find the SSH port of the running VM process (`krunkit` or `vfkit`):

```bash
ps aux | grep -E "krunkit|vfkit"
```

Look for the 5-digit port number next to `ssh` or `127.0.0.1`, then shut down the VM cleanly using your existing SSH key:

```bash
ssh -i ~/.local/share/containers/podman/machine/machine -p <PORT> core@127.0.0.1 "sudo shutdown -h now"
```

Wait 5 seconds and run `ps aux | grep -E "krunkit|vfkit"` again to confirm the process has stopped.

## 3. Re-initialize the machine to regenerate the JSON config
Run `podman machine init` using the exact same machine name (`podman-libkrun`) and provider (`libkrun`). **Do not** run `podman machine reset`, so your existing SSH keys remain intact:

```bash
CONTAINERS_MACHINE_PROVIDER=libkrun podman machine init podman-libkrun
```

*(Optional: Add `--cpus` and `--memory` flags if you previously customized those resources, e.g., `--cpus 4 --memory 8192`.)*

## 4. Restore your original 100 GB disk
Overwrite the newly created blank disk with your backed-up disk image:

```bash
mv -f ~/podman-disk-backup/podman-libkrun-arm64.raw ~/.local/share/containers/podman/machine/libkrun/podman-libkrun-arm64.raw
rmdir ~/podman-disk-backup
```

## 5. Start the machine and save the provider setting
Start your restored machine:

```bash
CONTAINERS_MACHINE_PROVIDER=libkrun podman machine start podman-libkrun
```

Save `libkrun` as your default provider in `~/.bash_profile` so you don't need to type the environment variable prefix every time:

```bash
echo 'export CONTAINERS_MACHINE_PROVIDER=libkrun' >> ~/.bash_profile
source ~/.bash_profile
```