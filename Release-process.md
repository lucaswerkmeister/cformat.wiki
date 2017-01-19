Release process for cformat 1.3.1. *Not* based on the release processes for ast, formatter or ceylond since cformat is not published to Herd. No reproducible build. Pure bliss.

We do want to test it, though, so let’s see if we can build it using the ceylond from Herd. Since we want to test a systemd service, we need a full OS running, so `--ephemeral` doesn’t cut it (with `--ephemeral --boot`, we lack the root login). Let’s actually create a persistent container for this, even if we won’t use the build artifacts.

```sh
sudo machinectl clone Debian-Jessie-{ceylondeps,cformat}-1.3.1
```

Unfortunately, the systemd inside the container is too old for `machinectl shell` support, so we will end up using `systemd-nspawn --boot` after all – but first, we have to set a root password.

```sh
sudo systemd-nspawn -M Debian-Jessie-cformat-1.3.1
passwd
```

Now, we should be able to log in.

```sh
sudo systemd-nspawn -M Debian-Jessie-cformat-1.3.1 --boot
```

First, install some extra dependencies, because the usual ceylondeps don’t include the packages necessary to build C programs.

```sh
apt install build-essential
```

Also, set up locale, because cformat contains UTF-8 code.

```sh
apt install locales
dpkg-reconfigure locales # enable en_US.UTF-8 (as of this writing: 146 on Jessie, 152 on Stretch)
export LC_ALL=en_US.UTF-8 # ignore bash’s warning
```

Now, build cformat.

```
cd /opt
git clone https://github.com/lucaswerkmeister/cformat.git
cd cformat
make install
```

And test it. (Debian’s systemd is also too old for `systemctl enable --now`.)

```sh
systemctl --user daemon-reload
systemctl --user enable cformat.socket
systemctl --user start cformat.socket
PATH="$PATH:$(systemd-path user-binaries)"
for i in {1..5}; do time printf 'shared\n void  run ( )\n=>   print("Hello, ``  process . arguments.first else "World"  ``!");' | cformat --pipe; done
```

All runs after the first one should be instantaneous.

Write and create the tag.

```sh
git tag -s -F CHANGES 1.3.1
```

Push the tag. Go to the GitHub release page and edit the tag to turn the message into proper Markdown (mostly: undo line breaking). Publish the GitHub release. Send out the release announcement.