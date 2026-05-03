# Bubblewrap on Ubuntu

How to get Bubblewrap sandboxing (`bwrap`) working reliably on Ubuntu 24.04 without globally disabling Ubuntu’s AppArmor protection for unprivileged user namespaces.

## TL;DR

Quick instructions. For more detail, read the Details sections below.

### Get a new profile

Download **one** of these AppArmor profiles:

- **Recommended:** [`bwrap-userns-restrict`](profiles/24.04/bwrap-userns-restrict)  
  Allows `bwrap` to create user namespaces, but prevents programs launched inside the sandbox from creating more namespaces.

- **Fallback:** [`bwrap-userns`](profiles/24.04/bwrap-userns)  
  Allows `bwrap` and anything running inside the sandbox to create user namespaces. Less strict. You should read [Solution 2: Allow bwrap or tool to create namespaces](#solution-2-allow-bwrap-or-tool-to-create-namespaces) if you go this route.

### Install it

The steps are the same for both profiles, except for the filename.

The examples below use `bwrap-userns-restrict`. Replace it with `bwrap-userns` if you are installing the fallback profile.

Copy the profile into `/etc/apparmor.d/` and load it:

```bash
sudo cp bwrap-userns-restrict /etc/apparmor.d/
sudo apparmor_parser -r /etc/apparmor.d/bwrap-userns-restrict
```

To roll back, unload the profile first, then remove the file:

```bash
sudo apparmor_parser -R /etc/apparmor.d/bwrap-userns-restrict
sudo rm /etc/apparmor.d/bwrap-userns-restrict
```

## Details

### The wrong solution

I've seen this suggested often, probably because it is by far the simplest way to get things running again. **I do NOT recommend this solution:**

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

By doing this, you are disabling a security feature that Ubuntu added to protect against certain types of exploits that need access to create `namespaces` to work.

With `apparmor_restrict_unprivileged_userns` enabled, apps running as a regular user cannot create new namespaces (the thing that makes containers and `bwrap` sandboxing work), unless they have specifically been allowed to do so through an AppArmor profile.

If you don't care about that extra layer of security, then yes, this will fix your problem. I *do* care about that extra security, so this is **not** something I will recommend.

## The right solution(s)

I believe there are 2 solutions that align with the official way Ubuntu does these things in 24.04, neither of which requires globally disabling `apparmor_restrict_unprivileged_userns`.

### Solution 1: bwrap-userns-restrict

In Ubuntu 24.04.02 they added the `bwrap-userns-restrict` AppArmor profile, which allows `bwrap` to create a namespace, but children of `bwrap` will _not_ be allowed to do so. This is the best approach, but unfortunately the update broke a lot of Flatpaks and they had to roll the change back. I tested this myself, and can confirm that some flatpaks did break after a while.

However, I found the solution to this issue in Ubuntu 25.04, where `bwrap-userns-restrict` is back and part of the default install. But they changed a few things and by porting those changes to 24.04 i now have it running _without any flatpak issues_.

You can get a pre-made apparmor profile [here](profiles/24.04/bwrap-userns-restrict)

or if don't like using the pre-made, you can make your own by doing `apt install apparmor-profiles`, copy /usr/share/apparmor/extra-profiles/bwrap-userns-restrict somewhere and apply this simple [patch](profiles/24.04/bwrap-userns-restrict.patch)

To install, see the [Installing it](#installing-it) section above.

### Solution 2: Allow bwrap or tool to create namespaces

Ubuntu 24.04 already uses this method in over 90 other AppArmor profiles, so we can probably say it's sane to do for us as well. We basically just create a copy of one of these existing profiles, e.g. `/etc/apparmor.d/flatpak`, and replace the names inside with `bwrap`.

You can get a pre-made apparmor profile [here](profiles/24.04/bwrap-userns).

This allows all instances of `bwrap` to create namespaces at will. This should "just work", but the drawback is that this also allows any program inside the bwrap sandbox to create namespaces, which is less strict than solution 1 above. A much better solutoin would be to point the profile to the parent tool, instead of `bwrap` directly, if you have that option. You do this by editing the profile and changing this line: 

```bash
profile bwrap_userns /usr/bin/bwrap flags=(unconfined) {
```

to point to your tool instead. Eg if the tool is codex:

```bash
profile codex_userns /path/to/codex flags=(unconfined) {
```

That way, you grant namespace creation to your tool, and not to all unrelated instances of `bwrap`. But like before, anything running inside the sandbox will still be able to create namespaces, which is why **Solution 1** is preferred.

To install, see the [Installing it](#installing-it) section above.



